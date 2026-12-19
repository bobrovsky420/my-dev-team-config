# my-dev-team-config (moved)

**This repository is retired.** On 2026-12-19 its content moved into
[my-dev-team](https://github.com/bobrovsky420/my-dev-team):

| Was here | Now in my-dev-team |
|---|---|
| `models.yaml` | `registry/models.yaml` |
| `partials/*.md` | `registry/partials/*.md` |
| `scripts/sync_models.py`, `scripts/sync_partials.py` | `scripts/` |
| The schema and how to sync | `registry/README.md` |

The last commit with the full content is `944b4b5`. The history stays in this
repository.

The VS Code extension can still get its model files and partials, on demand:

```sh
# in a my-dev-team checkout
python scripts/sync_models.py --vscode ../my-dev-team-vs-code
python scripts/sync_partials.py --vscode ../my-dev-team-vs-code
```
