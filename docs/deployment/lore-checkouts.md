# Lore checkouts

Kubernetes and Agent Sandbox sessions accept `lores://lore.example.com/game#main@369`.
A branch without a revision selects its latest revision. A 64-digit hash is used
unchanged. Git URLs retain existing behavior; Git clone options do not apply to
Lore. Other managed providers reject Lore before provisioning. Local hosts can
continue using their own Lore login and existing checkout.

Install Lore 0.11.0 or later in the runner image: the CLI must read
`LORE_IDENTITY_TOKEN` and support `clone --view` and `clone --revision`. Configure the server:

```yaml
oidc_lore:
  upstream_url: https://lore.example.com
  audience: lore
  scope: openid lore-access
  machine_client_id: machine-exchange
  machine_client_secret_env: LORE_EXCHANGE_CLIENT_SECRET
  machine_scope: openid lore-access
  repositories:
    lores://lore.example.com/game:
      view: |
        /Content
        /Binaries
        /Intermediate
  machine_principals: []
```

`view` is native Lore view-file text: patterns exclude paths and `!` rules
reinclude them. Omit it to clone all files. Size the disk for the intended view.
Allowed URLs must match the upstream host and port, and cannot contain
credentials, query strings, fragments, escaping or traversal. Session refs are
not included in the repository allowlist.

A key ending in `/*` (for example `lores://lore.example.com/goalables/*`) admits
any remote that starts with the key minus `*` followed by exactly one non-empty
path segment, and uses that entry's `view`. Nested paths are not admitted, the
match is case-sensitive, and `*` is only valid as the final `/*`. An exact key
takes precedence over prefix keys; among prefix keys the longest wins.

The identity provider must allow renewable token exchange. Tokens must retain
the owner's subject, have the configured audience and identify the exchanging
client. Lore and its auth bridge must trust that issuer, audience and client,
and receive the claims their authorization policy requires. An Omnigent login
token does not automatically meet those requirements. Sign in again or renew
API delegation after enabling Lore.

Lore grants are encrypted separately from MCP grants and refreshed under the
credential store's rotation lock. Machines require a current Omnigent identity
binding and an explicit entry in `machine_principals`; there is no shared-bot
fallback. The empty list disables machines.

Preparation clones into staging before publishing the checkout. Retained
checkouts must match the recorded path, repository and requested ref, and retain
`.lore` metadata. They are never automatically synchronized, reset or reconfigured
on wake. Unrelated or changed directories are not overwritten.

Managed POSIX hosts install a wrapper that obtains a fresh short-lived token for
each Lore command through a loopback relay. When the runner image has the Lore CLI,
the host installs it at startup if the session has a registered checkout or the
server has `oidc_lore` configured, so a session started without a Lore workspace
can still clone an allowed repository. Without either, the wrapper is not
installed. Commands outside a registered checkout run without a managed
credential. The wrapper supports
`lore clone <url> [target]` (also `lore repository clone`) with `--branch` or
`--revision`, applies the configured view, and registers successful copies for
subsequent credential renewal. Other clone options fail explicitly. Commands in
nested checkouts use the most specific registered root. The host capability stays in host
memory; helper configuration contains no tokens. IdP refresh tokens stay on the
backend. Local hosts are untouched, including Windows hosts with their own login.
Login shell profiles must retain `$HOME/.omnigent/lore/bin` in `PATH` when
the managed wrapper exists. The CLI receives its short-lived token in `LORE_IDENTITY_TOKEN`, not on its
command line; other Lore credential variables are removed from its environment.
Processes running as the same user inside the sandbox can still read it while
the command runs. The sandbox is the
trust boundary. A long-running CLI command cannot renew its token midway through
execution; validate intended checkout duration against token lifetime.

The repository list limits credential delivery, not Lore permissions. A token
can exercise all permissions Lore grants its identity until expiration. Enforce
repository and read/write boundaries in Lore or its auth bridge before enabling
restricted bots.

## Verification

Create a session at an allowed URL/ref and read a known included file. Confirm
excluded paths are absent. Run `lore status`, write a file, suspend and wake the
session, then run `lore status` again and confirm the file survives. Expire a
delegation and verify the next command refreshes it. Revoked identities must fail
without substituting another identity. Check the largest intended view against
disk capacity and token lifetime before enabling users.

File and shell tools work with these workspaces. Git worktrees, GitHub PR panels
and repository-wide Git change tracking do not acquire Lore equivalents.
