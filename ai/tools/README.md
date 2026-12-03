# run_script_k8s wiring

`ai/tools/run_script_k8s.yaml` is driven entirely by context knobs. The live
`_agent_tool_call` definition lives in the control repo (hd-home
`ai/contexts.yaml`, hd-cli `ai-contexts.yaml.tmpl`); below is the end state.

## Complete, runnable end state

```yaml
contexts:
  _agent_tool_call:
    run_script_k8s:
      run_script_k8s_image: charleshoney/agent-exec:latest
      run_script_k8s_system: k8s_default
      run_script_k8s_secret_driver_tag: 4.0.0-alpha4   # a release containing the features you rely on
      run_script_k8s_secret_driver: hd-driver-vault
      agent_script:
        identity:
          env+:
            - name: GH_TOKEN
              value: hd-lookup:secrets/data/hd-home/daemon#github_pat
            - name: VAULT_ADDR
              value: http://vault.example:8200
            - name: VAULT_K8S_ROLE
              value: hdci-daemon
            - name: VAULT_K8S_TOKEN_PATH
              value: /var/run/secrets/vault/token
          volumes+:
            - name: hd-vault-token            # must NOT be named kube-api-access*
              projected:
                sources:
                  - serviceAccountToken:
                      path: token
                      expirationSeconds: 3600
                      audience: vault
          volumeMounts+:
            - name: hd-vault-token
              mountPath: /var/run/secrets/vault
              readOnly: true
```

Compose with `env+`, `volumes+`, `volumeMounts+`: a `+` key extends the
inherited list, a plain `env`, `volumes` or `volumeMounts` key replaces it — and
losing `local-storage` breaks the exec entrypoint.

## Kubernetes API token: declare nothing

`serviceAccountName: hdci-daemon` is pinned by the workflow (a privilege
selector, not a caller knob) and `automountServiceAccountToken` defaults to true,
so the admission plugin mounts its own `kube-api-access-<hash>` volume at
`/var/run/secrets/kubernetes.io/serviceaccount` and `kubectl` just works. Never
mount anything there: the plugin silently skips its own mount when a user mount
occupies the path.

## Vault token with a non-default audience

One projected service account token carries exactly one audience, so a vault
role asking for `audience: vault` gets its own `serviceAccountToken` source, its
own volume and its own path, as above. Two audiences mean two sources with
distinct `path` values — never under the default service account directory, and
never a volume named with the plugin-owned `kube-api-access` prefix.
`VAULT_K8S_TOKEN_PATH` tells the vault driver which file to read.

## Cache caveat

`start_exec_k8s_container` snapshots the rendered pod per `unified_convo_id`
(`cache_key`) with a 24h Redis TTL, so after changing this wiring start a new
conversation or pass `force-cache-refresh: true`.
