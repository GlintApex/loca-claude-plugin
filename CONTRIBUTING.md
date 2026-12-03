# Contributing

This is a public repository. A few rules keep its history clean:

- **Commit identity**: every commit must use `GlintApex <support@glintapex.com>` as both author and committer.
  A local `pre-push` hook enforces this.
- **Merging pull requests**: do **not** use any GitHub merge button or `gh pr merge` (merge, squash *or* rebase).
  GitHub writes the commits it creates with the identity of whoever merges, which would put a personal account into
  the public history. Instead, once the pull request's checks pass, fast-forward `main` locally to the reviewed
  commits and push them (`git push origin <branch>:main`); GitHub then marks the pull request as merged.
  The branch must be rebased onto the current `main` first so the push is a fast-forward.
- **Plugin version**: `plugins/loca/.mcp.json` pins an exact `@glintapex/loca-mcp` version. Bump it only to a version
  that is already published on npm.
