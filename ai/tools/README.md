# run_script_k8s wiring

`ai/tools/run_script_k8s.yaml` is driven entirely by context knobs. The live
`_agent_tool_call` definition lives in the control repo (hd-home
`ai/contexts.yaml`, hd-cli `ai-contexts.yaml.tmpl`); below is the end state.

## Complete, runnable end state

```yaml
contexts:
  _agent_tool_call:
    run_script_k8s:
      # Pin a concrete tag: the exec container runs with imagePullPolicy: Always,
      # so `:latest` re-pulls on every pod and the contents move under you.
      run_script_k8s_image: charleshoney/agent-exec:go1.27
      run_script_k8s_system: k8s_default
      # VAULT_K8S_TOKEN_PATH below only works on a driver built after
      # honeydipper#906: 4.1.0-dev.1 or later. Neither 4.0.0-alpha4 nor the
      # newer 4.0.0 knows the option, so "pick the newest stable" does not help.
      run_script_k8s_secret_driver_tag: 4.1.0-dev.1
      run_script_k8s_secret_driver: hd-driver-vault
      agent_script:
        identity:
          env+:
            # Nothing in this feature needs GH_TOKEN; it is here only to show an
            # `hd-lookup:`. The key name is project-specific: this README quotes
            # hd-home's `daemon#github_pat`, while hd-cli generates
            # `secrets/data/{{ .ProjectName }}/git#pat` for the same variable.
            - name: GH_TOKEN
              value: hd-lookup:secrets/data/<your-project>/git#pat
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

Compose with `env+`, `volumes+` and `volumeMounts+`. A plain `env`, `volumes` or
`volumeMounts` key replaces the list inherited from earlier layers; the
workflow's own `+` keys are appended after that, so `local-storage` survives
either way — but use `+` anyway, or you silently drop earlier entries.

That tag is pinned in three places today and they move together: hd-home
`ai/contexts.yaml`, hd-cli `internal/config/configs/ai-contexts.yaml.tmpl`, and
the browser pod's init-container literal in hd-home `ai/workflows/browser.yaml`.
hd-home `deploy/browser/test_guidance.py` fails when the browser literal and
hd-home `ai/contexts.yaml` disagree; the hd-cli template is the third pin and
nothing tests it. So it is a three-file bump, not a knob flip. All three are on
`4.0.0-alpha4` today, which is why Phase-3 wiring has to move them together.

## Kubernetes API token: declare nothing

`serviceAccountName: hdci-daemon` is pinned by the workflow (a privilege
selector, not a caller knob) and `automountServiceAccountToken` defaults to true,
so the admission plugin mounts its own `kube-api-access-<xxxxx>` volume at
`/var/run/secrets/kubernetes.io/serviceaccount`. That *authenticates* `kubectl`
as `hdci-daemon`; whether it may read whatever you asked for is RBAC bound to
that ServiceAccount in the job's namespace. Expect 403, not 401, for a missing
verb.

That account and the RBAC that authorizes it must exist in the namespace the Job
lands in, and the template sets none: the namespace comes from `$sysData.namespace`
on the k8s system named by `run_script_k8s_system` (`default` when unset). So
`run_script_k8s_system: k8s_default` above means `hdci-daemon` and its bindings
have to be in `default`. hd-home hit exactly this on the browser pod — the
account lives in `hd-browser`, the job landed in `default`, and the driver
reported `serviceaccount "hd-browser" not found`.

Do not mount anything at that path in *this* pod: when a user mount already
occupies it the plugin adds no token at all, so `kubectl` presents nothing and
whatever you mounted there is used by accident. A pod that sets
`automountServiceAccountToken: false` and never talks to the apiserver is
different — hd-home's browser pod deliberately mounts a vault-audience token at
exactly that path, and that is safe *because* it turns automount off.

## Vault token with a non-default audience

One projected service account token carries exactly one audience, so a vault
role asking for `audience: vault` gets its own `serviceAccountToken` source, its
own volume and its own path, as above. Two audiences mean two sources with
distinct `path` values — never under the default service account directory, and
never a volume named with the plugin-owned `kube-api-access` prefix (the browser
pod is the deliberate exception: automount off, no apiserver).
`VAULT_K8S_TOKEN_PATH` tells the vault driver which file to read; the same driver
also honours `VAULT_K8S_TOKEN_ENV`, the *name* of an env var holding the token.
Set one of them: when both are set the path wins and the driver logs a warning
once per server.

## Cache caveat

`start_exec_k8s_container` snapshots the rendered pod per `unified_convo_id`
(`cache_key`) with a 24h Redis TTL, so after changing this wiring start a new
conversation, or set `force-cache-refresh: true` in the caller's *context* — it
is a ctx variable, not a tool input (the tool takes only `script`).
