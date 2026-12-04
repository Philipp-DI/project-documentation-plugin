# Session file

`docs/.doc-session.md` holds the run's state. It must be gitignored: when creating it, add `docs/.doc-session.md` to the repo's `.gitignore` and tell the user to commit that line.

```markdown
# Doc session: <scope>

## Status
| Phase | State |
|---|---|
| 1 Scope | done / open |
| ... | |
| 8 Doubt pass | |

## Scope
- Scope: <branch / feature / ticket>
- Audience: <...>
- Language: <...>
- Format: <md|html|pdf> (<one-line reason>)

## Consumer trace
| Artifact | Consumers | Class |
|---|---|---|

## Decision records
<records in decision-record.md format>

## Open frontier
<questions for the next round>

## Test matrix / shot list
| # | Case | Variant | Expected | File | ✓ |
|---|---|---|---|---|---|

## Lessons learned
- ...
```
