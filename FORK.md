# Fork maintenance guide

Personal fork of Traefik. `fork` = `k3k8/traefik` (ours),
`origin` = `traefik/traefik` (upstream).

> Upstream is read-only for this fork: open no pull request, issue or
> comment there from this work.

> **Base is a release tag of the v3.7 line, not a branch.** Production runs
> stable tags. `master` in the fork is an old copy of upstream's and is not
> used.

## Branch structure

```
feature/quic-mtu-config     ← what production runs: a release tag + our commits
rebase/quic-mtu-v<version>  ← the next version, until it is reviewed
backup/quic-mtu-<version>   ← where feature/quic-mtu-config was before a move
```

Our commits sit linearly on top of the tag, so
`git log <tag>..feature/quic-mtu-config` is the whole fork.

## What this fork changes

Deliberately small. Check upstream before adding anything here.

| Area       | Files                                                                                  | Why                                                                                            |
| ---------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| QUIC MTU   | `pkg/config/static/entrypoints.go`, `pkg/server/server_entrypoint_tcp_http3.go`        | HTTP/3 over Tailscale black-holes, and upstream has no option for the packet size. See below.  |
| Image CI   | `.github/workflows/build-push.yml`                                                     | Builds `ghcr.io/k3k8/traefik` for amd64 and arm64.                                             |

### The QUIC MTU patch in one paragraph

Tailscale's path MTU is 1280 bytes for the whole IP packet. quic-go's path
MTU discovery probes larger sizes, and Tailscale drops those silently. The
patch exposes quic-go's `InitialPacketSize` and `DisablePathMTUDiscovery` as
`http3.initialPacketSize` and `http3.disablePathMTUDiscovery` on an entry
point. Production sets 1252, not 1280, because the value is the UDP payload:
1280 - 20 (IPv4 header) - 8 (UDP header). IPv6 would need 1232. Production
also sets `QUIC_GO_DISABLE_GSO=true`.

Drop the patch when upstream's `HTTP3Config` gains equivalent fields. As of
v3.8.3 and `master` on 2026-12-22 it has none.

## Tracking upstream

Follow the v3.7 patch releases once a month, and at once when the release
notes list an advisory (GHSA) that applies to our configuration.

> v3.7 left active support on 2026-11-23 and only receives critical bug and
> security fixes (`docs/content/deprecation/releases.md` upstream has the
> dates). The commits also apply cleanly to v3.8.3; moving to v3.8 is a
> separate step with its own migration notes, and has not been tried.

```bash
git fetch origin --tags
git log --oneline <old tag>..<new tag> | wc -l
git diff <old tag> <new tag> -- docs/content/migrate/v3.md       # behaviour changes
git diff <old tag> <new tag> -- go.mod | grep quic-go            # the patch sits on quic-go
git diff <old tag> <new tag> -- Dockerfile webui/.nvmrc .go-version .github/workflows/template-webui.yaml
```

1. Compare the advisories and the migration notes with what production uses:
   `infrastructure/traefik/` in `k3k8/k8s`, and the Middleware, TLSOption,
   ServersTransport and Ingress resources in the cluster.
2. Put the commits on the new tag, in a worktree:

   ```bash
   git worktree list && git branch --list 'rebase/*'   # is another session on it?
   git worktree add -b rebase/quic-mtu-v<new> ../traefik-worktrees/v<new> 'v<new>^{commit}'
   git cherry-pick <old tag>..feature/quic-mtu-config
   ```

3. When quic-go moved, read what it now does with `InitialPacketSize` and
   `DisablePathMTUDiscovery`.
4. Test. `integration/` starts and signals real processes, so leave it out:

   ```bash
   go build ./... && go test ./pkg/... ./cmd/...
   ```

5. Set the new tag in `build-push.yml`, in its own commit, **before the first
   push**: the workflow pushes whatever tag the branch head names.
6. Push the `rebase/` branch. The workflow builds the image; check it with
   `docker run --rm ghcr.io/k3k8/traefik:<tag> version`.
7. Open two draft pull requests: this branch into `feature/quic-mtu-config`
   (to read, not to merge: the diff includes upstream's changes), and the tag
   in `k3k8/k8s` (`infrastructure/traefik/values.yaml` and
   `docs/maintenance/versions.md`).
8. After the owner's OK, move the branch:

   ```bash
   git push fork fork/feature/quic-mtu-config:refs/heads/backup/quic-mtu-<old>
   git push --force-with-lease fork rebase/quic-mtu-v<new>:feature/quic-mtu-config
   ```

   This runs the workflow again, which rebuilds the same tag from the same
   commit.

## Building and deploying

A push to `feature/quic-mtu-config` or `rebase/quic-mtu-*` runs
`build-push.yml`, which pushes `<version>-quic` and `<commit sha>`.

- The tag must parse as semver, because the Helm chart compares `image.tag`
  with version ranges. A name such as `quic-mtu-fix` does not render.
- Never reuse the tag of an earlier upstream version: production pulls it by
  name.
- The chart is upstream's, set in `k3k8/k8s`. Merging there only marks the
  app OutOfSync; the owner syncs it in Argo CD. Traefik has one replica and
  all outside traffic goes through it, so long connections drop at the sync.

## History

| Date       | Base    | Notes                                                                                                                                                                   |
| ---------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-10-22 | v3.7.16 | Clean.                                                                                                                                                                  |
| 2026-12-22 | v3.7.23 | Clean. Go 1.27 and quic-go 0.65; the packet size still holds at 1252. The WebUI needs Node 26, which no longer ships corepack, so the workflow now reads `webui/.nvmrc`. |
