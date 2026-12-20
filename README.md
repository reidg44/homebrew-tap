# homebrew-tap

Homebrew formulae for reidg44's tools.

```bash
brew install reidg44/tap/aretheydown
brew install reidg44/tap/disk-cleanup
```

| Formula        | Source                                                          |
| -------------- | --------------------------------------------------------------- |
| `aretheydown`  | [reidg44/aretheydown](https://github.com/reidg44/aretheydown)   |
| `disk-cleanup` | [reidg44/disk-cleanup](https://github.com/reidg44/disk-cleanup) |

`platform-status` was renamed to `aretheydown` (`formula_renames.json`), so `brew upgrade` moves an old install over.

Changes to `main` go through an approved pull request.

- `aretheydown`: to release a new version, set `tag:` and `revision:` in the formula to the new tag and its commit, open a PR, and after it merges run `brew update && brew upgrade aretheydown`.
- `disk-cleanup`: the formula is generated. Each disk-cleanup release opens a PR here with the new archive URLs and checksums. Don't edit it by hand.
