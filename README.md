# DevOps Journal

[![Journal checks](https://github.com/Kabha1/devops-journal/actions/workflows/journal-checks.yml/badge.svg?branch=main)](https://github.com/Kabha1/devops-journal/actions/workflows/journal-checks.yml)

My learning journal from the DevOps course. I keep my notes and cheat
sheets here, and the repository checks itself with a GitHub Actions
pipeline, so it doubles as my first CI project.

## What's inside

| File                                       | What's in it                    |
| ------------------------------------------ | ------------------------------- |
| [git-cheatsheet.md](git-cheatsheet.md)     | Branching, merging, push / pull |
| [undo-guide.md](undo-guide.md)             | Undo mistakes in Git            |
| [linux-cheatsheet.md](linux-cheatsheet.md) | The basic Linux commands        |
| [notes.md](notes.md)                       | Course notes and ideas          |

The undo guide is a table of everyday mistakes, the command that fixes
each one (`restore`, `revert`, `reset`, `stash`, `commit --amend`) and
whether it is safe once the commits are pushed.

## CI pipeline

[`.github/workflows/journal-checks.yml`](.github/workflows/journal-checks.yml)
runs two jobs in parallel.

### Job: check

- `README.md` exists
- no empty `.md` files
- no `.env` file was committed, so secrets never end up in the repo

### Job: markdown

- every Markdown file passes
  [markdownlint](https://github.com/DavidAnson/markdownlint-cli2), with the
  rules set in [`.markdownlint.yaml`](.markdownlint.yaml)

### When it runs

| Trigger             | When                                          |
| ------------------- | --------------------------------------------- |
| `push`              | every push to `main`                          |
| `pull_request`      | every pull request                            |
| `schedule`          | every Monday at 06:00 UTC                     |
| `workflow_dispatch` | by hand from the Actions tab, with a reason   |

## Run the checks locally

```bash
npx --yes markdownlint-cli2@0.24.0 "**/*.md"
```

## Author

Mohammed Kabha

- GitHub: <https://github.com/Kabha1>
- LinkedIn: <https://www.linkedin.com/in/muhammad-kabha-7b0a19421>
