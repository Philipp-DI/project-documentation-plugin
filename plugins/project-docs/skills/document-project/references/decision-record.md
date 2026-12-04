# Decision record

One record per decision, inline in the doc's "Entscheidungen" section. Switch to one file per record under `docs/adr/` only when there are more than ~8 records or several features in scope.

```markdown
### E<n>: <decision as a short statement>

- **Kontext:** the situation or requirement that forced a choice. Cite the task, a constraint, or a platform behaviour.
- **Entscheidung:** what was chosen. Cite the object/file.
- **Verworfene Alternativen:** each alternative with the reason it lost. At least one; "the platform standard" is usually one of them.
- **Konsequenz:** what follows: limitations, follow-up work, what a maintainer must not change without re-deciding.
- **Status:** belegt (verified in code/test) | zu prüfen (stated by the author, not yet verified)
```

A record with no rejected alternative is a _what_, not a _why_: send it back to the interview.
