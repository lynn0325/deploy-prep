# deploy-prep

A harmless GitHub Action that prepares a web source folder for deployment.

Instead of writing build info itself, it **delegates** that step to
[`lynn0325/build-tool@v1`](https://github.com/lynn0325/build-tool) via `uses:` —
this is the "reference" pattern, where one composite action calls another action.

## What it does

1. Calls `lynn0325/build-tool@v1` to stamp a `build-info.json` into the web source folder.
2. Tidies the web source (removes `*.map` and `.DS_Store` dev-only files).

## Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `source-dir` | no | `.` | Web source folder to prepare for deployment. |

## Usage

```yaml
- uses: lynn0325/deploy-prep@main
  with:
    source-dir: ./public
```

## How the reference works

```yaml
# inside deploy-prep/action.yml
runs:
  using: 'composite'
  steps:
    - uses: lynn0325/build-tool@v1   # <-- references another action
      with:
        target-dir: ${{ inputs.source-dir }}
```

The `uses: lynn0325/build-tool@v1` line is the whole point: deploy-prep does not
duplicate build-tool's logic, it just calls it.
