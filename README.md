# language-formatters-pre-commit-hooks pre-commit hook

pre-commit hook of language-formatters-pre-commit-hooks with conda as a `language` / package manager.

For pre-commit: see [here](https://github.com/pre-commit/pre-commit)

For language-formatters-pre-commit-hooks: see [here](https://github.com/macisamuele/language-formatters-pre-commit-hooks)

## Using language-formatters-pre-commit-hooks with pre-commit and conda:

Add this to your `.pre-commit-config.yaml`

```yaml
 - repo: https://github.com/quantco/pre-commit-mirrors-language-formatters-pre-commit-hooks
   rev: ''  # Use the sha / tag you want to point at
   hooks:
     - id: language-formatters-pre-commit-hooks-conda
```
