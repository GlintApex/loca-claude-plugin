# Contributing

This is a public repository. A few rules keep its history clean:

- **Commit identity**: every commit must use `GlintApex <support@glintapex.com>` as both author and committer.
  A local `pre-push` hook enforces this.
- **Merging pull requests**: always use **rebase merge** (`gh pr merge --rebase`, or "Rebase and merge" on GitHub).
  Do not use merge commits or squash merges: GitHub creates those commits with the identity of the person who clicks
  merge, which would put a personal account into the public history.
- **Plugin version**: `plugins/loca/.mcp.json` pins an exact `@glintapex/loca-mcp` version. Bump it only to a version
  that is already published on npm.
