# xl-cron

Cron expressions and a scheduler, for the xlang programming language.

## Commits

- Never add `Co-Authored-By` trailers or any AI attribution to commits, pull requests, tags or release notes unless explicitly asked.
- Write short [Conventional Commits](https://www.conventionalcommits.org/) (`feat: ...`, `fix: ...`) that say what changed.
- release-please makes the releases from them; never edit `CHANGELOG.md` or `.release-please-manifest.json`, or push a version tag, by hand.

## Development

```sh
xl test                          # unit tests
xl run examples/demo.xl          # the examples of README.md
test/run.sh <xlc> <stdlib dir>   # what CI runs
```
