# Getting started

Install Klaiv and build your first model with the quick steps in the [README](../README.md#get-started). This guide covers the parts that need more room. First is the diagram-diff action, which renders your model changes for review on pull requests.

## Diagram diffs on pull requests

When a pull request changes your model, the Klaiv diagram-diff action renders the diagrams that changed and posts a single comment showing each one before and after. Reviewers see the change on the canvas instead of reading raw YAML.

You need a repository that already has a Klaiv model in it, and a workflow where model changes arrive through pull requests. The action runs on pull requests, not on direct pushes.

### 1. Add the workflow

Create `.github/workflows/klaiv-diagram-diff.yml` in your repository:

```yaml
name: Klaiv Diagram Diff
on:
  pull_request:
    types: [opened, synchronize, reopened]
    paths: ['architecture/**.yaml']
permissions:
  contents: write        # push rendered SVGs to the previews branch
  pull-requests: write   # post the diff comment
jobs:
  diff:
    runs-on: ubuntu-latest
    steps:
      - uses: klaiv-dev/diagram-diff-action@v1
        with:
          token: ${{ github.token }}
```

Commit it, open a pull request that edits a diagram, and the comment appears once the workflow finishes.

### What it creates

- A `klaiv-previews` branch that holds the rendered images. It is machine-managed and kept out of your main history, so you never edit it by hand.
- One comment on the pull request, updated in place each time you push, so it does not pile up.

The action itself lives at [klaiv-dev/diagram-diff-action](https://github.com/klaiv-dev/diagram-diff-action).
