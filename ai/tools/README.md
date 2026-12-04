# run_script_k8s wiring

`ai/tools/run_script_k8s.yaml` is driven entirely by context knobs: a deployment
wires it up in its own control repo, in the `_agent_tool_call` entry that exposes
the tool to the agent. Nothing in this repository pins those values.

## What an operator must add

Copy this into your control repo and replace the example values. The workflow
itself needs no edit for any of it — every knob below has a default, and this
block is the configuration on top of those defaults.

```yaml
contexts:
  _agent_tool_call:
    run_script_k8s:
      # Pin a concrete tag. The exec container runs with imagePullPolicy: Always
      # (that key under `start_exec_k8s_container`), so a floating tag re-pulls on
      # every pod and the contents move under you. The image must carry the
      # `hd-driver-*` builtins and `docker-entrypoint.sh`; it is not a plain shell
      # image.
      run_script_k8s_image: docker.io/example/agent-exec:<tag>
      run_script_k8s_system: k8s_default
      # Required in practice: the default is the placeholder CHANGE_ME, which is
      # not a valid name, so an unset knob fails at Job creation. See below.
      run_script_k8s_service_account: CHANGE_ME   # your ServiceAccount, in the target namespace
      # VAULT_K8S_TOKEN_PATH below only works on a driver built after
      # honeydipper#906: 4.1.0-dev.1 or later. Neither 4.0.0-alpha4 nor the
      # newer 4.0.0 knows the option, so "pick the newest stable" does not help.
      run_script_k8s_secret_driver_tag: 4.1.0-dev.1
      run_script_k8s_secret_driver: hd-driver-vault
      agent_script:
        identity:
          env+:
            # Nothing in this feature needs GH_TOKEN; it is here only to show an
            # `hd-lookup:` reference. Substitute a secret that exists where you
            # deploy — the item and the key name are both local to your setup.
            - name: GH_TOKEN
              value: hd-lookup:secrets/data/<project>/<item>#<key>
            - name: VAULT_ADDR
              value: http://vault.example:8200
            - name: VAULT_K8S_ROLE
              value: CHANGE_ME        # this deployment's Vault role for that ServiceAccount
            # Only if your Vault role sets an audience — for a role without one
            # this breaks the login. See the audience section below.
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

The block is additive: a deployment that only wants plain script execution can
stop at the image, system and service-account knobs and drop the
`agent_script.identity` half.

Two placeholders in that block fail in completely different places, and only one
of them is a knob in this file. The ServiceAccount one stops the run at Job
creation, loudly. The Vault role one is not read by this file at all — there is
deliberately no `run_script_k8s_vault_role` — so leaving `VAULT_K8S_ROLE` as
`CHANGE_ME` in your own `identity.env` lets the Job run, and it fails inside the
pod at Vault login: the late, opaque class of failure this document keeps coming
back to.

## What the defaults do, and the one thing that is not a knob at all

Every knob has a default, so the workflow itself runs with no context at all: the
k8s system falls back to `k8s_default`, the secret driver tag to `4.0.0-alpha4`,
the driver binary to `hd-driver-vault`, and the exec image to whatever the `image`
key under `start_exec_k8s_container` hard-codes, with a floating tag. The one
default that is not usable is the ServiceAccount: it is a placeholder, so the run
starts and fails at Job creation. That leaves the knob you must set, and the one
thing that is not a knob at all:

* `run_script_k8s_service_account` — **required in practice**, because its default
  is the placeholder `CHANGE_ME`. It is the ServiceAccount the Job runs as: the
  value `serviceAccountName` in `start_exec_k8s_container`'s first `with` layer
  reads, and the `{{ .ctx.… }}` copy further down the Job template renders. The Job
  is created with that name, so the account must exist in the target namespace
  before the first call, and it must be the identity your secret driver's Vault
  auth role expects — the Vault role name is deployment-specific and normally
  mirrors this name. The default is deliberately not the empty string: an empty
  `serviceAccountName` lets Kubernetes fall back to the namespace's `default`
  account, and the mistake then surfaces much later as an opaque 401/403 inside the
  container. `CHANGE_ME` is uppercase, so it is not a valid DNS-1123 subdomain and
  cannot silently authenticate anywhere: it fails synchronously at `createJob`,
  with the field named in the error. A valid-but-nonexistent name would be worse
  than either — it fails asynchronously, at pod creation, while the wait for the
  Job then waits on a Job that can never produce a pod. **Migration:** nothing that
  worked by following this document stops working — an account under that name was
  never part of the configuration it describes, and a Job created with that literal
  already failed at pod creation, so only *where* the failure appears changes. If
  your cluster happened to have an account by that name, that was incidental to the
  hard-coded literal: set the knob to it before you upgrade, and the tool keeps
  working with no other change. If you had edited that line in your own copy, the
  knob replaces your edit as well. The old name is no longer used anywhere.
* the `_agent_tool_call` entry above, which is what lets the agent call the tool
  at all. Without it, none of the knobs are reachable.

Before you test any of this: the rendered pod is cached per conversation, so a
conversation that already ran the tool keeps the old identity for up to 24h, and a
re-run there proves nothing — see **Cache caveat** below. And set the knob before
you upgrade, not after: a deployment tracking `v4-rc` re-pulls its configuration
within about a minute of the merge, so the placeholder goes live almost
immediately, and the breakage looks like new conversations failing at `createJob`
while a conversation already in flight keeps running on its cached pod.

## Composing the lists

Compose with `env+`, `volumes+` and `volumeMounts+`. A plain `env`, `volumes` or
`volumeMounts` key replaces the list inherited from earlier layers; the
workflow's own `+` keys are appended after that, so `local-storage` survives
either way — but use `+` anyway, or you silently drop earlier entries.

## The secret driver tag

The tag is a per-deployment setting, and the same image is often pinned in more
than one place: the agent tool context here, plus any other pod whose init
container or sidecar runs the same image. Nothing enforces that those pins
agree, so if you set it twice, keep it in sync by hand — a half-bumped
deployment works in one place and not in the other.

A tag that predates honeydipper#906 silently ignores `VAULT_K8S_TOKEN_PATH` and
`VAULT_K8S_TOKEN_ENV`: the driver starts, reads the token from the default
service account path instead, and nothing logs a complaint. `4.1.0-dev.1` is the
first build with the option; neither `4.0.0-alpha4` nor `4.0.0` has it, so
"the newest stable" is not enough. The default is one of those builds, so setting
anything in the Vault part without this knob leaves it silently ignored.

## Kubernetes API token: declare nothing

The Job runs as the ServiceAccount named by `run_script_k8s_service_account` (a
privilege selector, and a caller knob — see above) and
`automountServiceAccountToken` defaults to true, so the admission plugin mounts
its own `kube-api-access-<xxxxx>` volume at
`/var/run/secrets/kubernetes.io/serviceaccount`. That *authenticates* `kubectl`
as that ServiceAccount; whether it may read whatever you asked for is RBAC bound
to the account in the Job's namespace. Expect 403, not 401, for a missing verb.

The account and the RBAC that authorizes it must exist in the namespace the Job
lands in, and the template sets none: the namespace comes from
`$sysData.namespace` on the k8s system named by `run_script_k8s_system`
(`default` when unset). So `run_script_k8s_system: k8s_default` above means the
account and its bindings have to be in `default`. A mismatch surfaces at pod
creation as `error looking up service account <namespace>/<name>`, followed by
`serviceaccounts "<name>" not found` — it names the namespace it was expected in
as well as the account, so read the namespace half first: it is whatever
`run_script_k8s_system` resolved, and an account that exists in another namespace
fails here just the same.

Do not mount anything at that path in *this* pod: when a user mount already
occupies it the plugin adds no token at all, so `kubectl` presents nothing and
whatever you mounted there is used by accident. A pod that sets
`automountServiceAccountToken: false` and never talks to the apiserver is
different: a vault-audience token mounted at exactly that path is safe there,
because nothing else needs the directory. That is an exception for such a pod,
not a precedent for this one.

## VAULT_K8S_TOKEN_PATH: do not set it unless your Vault role requires it

Kubernetes auth accepts only a token whose `aud` the Vault *role* allows. If the
role sets `audience`, the pod must carry a token minted for it; if the role sets
none, the stock service-account token is accepted and nothing here applies.

That is a trap, because the two sides check differently: Vault looks at the
audience only when the role sets one, while the apiserver's TokenReview always
checks the presented JWT against its own `--api-audiences` (default
`https://kubernetes.default.svc`). A token minted with `aud: vault` satisfies that
check only where the cluster also lists `vault` in `--api-audiences` — an apiserver
flag, which means a cluster-admin change no pod configuration can reach, and the
reason this whole feature is opt-in. Where the cluster does not accept the
audience, the review comes back unauthenticated and Vault rejects the login,
reporting the service-account JWT as invalid; and where the role needs no audience
at all, setting `VAULT_K8S_TOKEN_PATH` breaks a deployment that works today.

The failure gives nothing away, since a rejected audience, a wrong role and an
expired token all end at the same login error. Before rolling this out, mint the
token, present it in a TokenReview and confirm it authenticates the
ServiceAccount: that step is what separates the three.

Every lookup then fails, not just the first: no client is cached, so each handler
call logs in again and fails identically. In the pod, `hd-lookup:` env values are
resolved in-process without a recover, so the container exits on the panic; over
RPC the lookup comes back as an error reply naming the server, role and source.

### One audience per token, one path per token

A projected token carries exactly one audience, so a role asking for
`audience: vault` gets its own `serviceAccountToken` source, volume and path, as
above. Two audiences mean two sources with distinct `path` values — never under
the default service account directory, and never a volume named with the
plugin-owned `kube-api-access` prefix (the exception noted above aside).
`VAULT_K8S_TOKEN_PATH` names the file to read and `VAULT_K8S_TOKEN_ENV` the *name*
of an env var holding the token; set one, since when both are set the path wins
and the driver logs a warning once per server.

### If you copied the earlier example

An earlier revision of `meta.notes` mounted a vault-audience token at
`/var/run/secrets/kubernetes.io/serviceaccount`, where it suppresses the plugin's
own API token, so in-cluster `kubectl` fails authentication with nothing pointing
at the mount. If your Vault role sets no `audience`, delete that mount and leave
`VAULT_K8S_TOKEN_PATH` unset: nothing else is needed, and freeing the path lets the
admission plugin inject its own API token again — the one `kubectl` needs and the
mount silently suppressed. If the role does set one, move the token to its own
path, set the knob, and confirm the cluster accepts that audience before rollout.

## Cache caveat

`start_exec_k8s_container` snapshots the rendered pod per `unified_convo_id`
(`cache_key`) with a 24h Redis TTL, so after changing this wiring — a driver tag
bump included — start a new conversation, or set `force-cache-refresh: true` in
the caller's *context*: it is a ctx variable, not a tool input (the tool takes
only `script`).
