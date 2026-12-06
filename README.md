# homelab-node-edge-config (template)

A starting point for an instance of [`davcs86/homelab-node-edge`](https://github.com/davcs86/homelab-node-edge): one
DigitalOcean droplet running headscale, Caddy, Gatus, ntfy and your tenants. This repository holds **your** values,
secrets (encrypted) and tenants; the platform's code runs from the commit its workflows pin.

Everything here is invented: names are on `example.com`, addresses are documentation ranges, and `secrets/` holds
fake values encrypted with a public test key. Replace all of it.

## Set up

1. **Create a private repository from this template** (Use this template → Create a new repository → Private).
2. **Fill the values** in `inventory/group_vars/all/main.yml`: domain, hostnames, DigitalOcean size and region, your SSH
   public keys, rate limits, monitoring. `schemas/instance.schema.json` in the platform lists each required value and
   its type; the `check-instance` workflow reports a missing or mistyped one by name. Set `inventory/hosts.yml` and
   `policy/policy.hujson` (headscale tags and grants) to match.
3. **Keys, secrets and settings**: follow the platform's *Rebuild from scratch* section
   ([README](https://github.com/davcs86/homelab-node-edge#rebuild-from-scratch)): five ed25519 keys, your recipients in
   `.sops.yaml`, the `production` environment (a required reviewer and its secrets) and the repository settings.
   Also create the **`PUSH_TOKEN`** secret in the `production` environment: `init-secrets`, `node-admin` and `deploy` commit
   state to `main` with it, and stop at their first step without it ("main only accepts PRs: set the PUSH_TOKEN secret").
   It is a fine-grained personal access token of yours: only this repository, **Contents: Read and write**, with an expiry. Restrict
   `production` to `main` first, and put the Repository admin role on the bypass list of the ruleset that makes `main` PR-only.
   Steps and failure messages:
   [github-push-token.md](https://github.com/davcs86/homelab-node-edge/blob/main/docs/runbooks/github-push-token.md).
4. **Run `init-secrets`** (Actions). It generates and encrypts the instance's secrets and commits them, replacing the fake ones.
5. **Run `deploy`** with mode `provision`, then `bootstrap`, then `tailnet` for every run after. `deploy` asks you to type
   the edge host's name as `inventory/hosts.yml` spells it.
6. **Run `verify`** (and add a `schedule:` to it and to `bump-tenants` if you want them daily; this template runs neither on a timer).

`check-instance` runs on every pull request and push; it needs no secret.

## Updating the platform

Every workflow here calls the platform's reusable workflow at one full commit (`uses: davcs86/homelab-node-edge/...@<sha>`).
Dependabot proposes a new commit weekly, two weeks after a release; review the platform's release notes, merge, and run `deploy`.

## This template

`refresh` copies the newest release's example instance over the template weekly (not `.github/`, not this README). It runs only in the template itself, never in a repository created from it.
