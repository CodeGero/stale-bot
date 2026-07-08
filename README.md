# Stale Bot

Automatically mark and close stale issues and pull requests.

## What it does
Labels issues/PRs that have had no activity for `days-until-stale` days as `stale`, then closes them `days-until-close` days later. Labels in `exempt-labels` are never touched.

> Requires `permissions: issues: write` and `pull-requests: write` on the job.

## Usage
```yaml
- uses: CodeGero/stale-bot@v1
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
    days-until-stale: '60'
    days-until-close: '7'
    stale-label: 'stale'
    exempt-labels: 'pinned,security,blocked'
```

## Inputs
| Input | Required | Default | Description |
|---|---|---|---|
| `github-token` | yes | — | Token with issue/PR write permission. |
| `days-until-stale` | no | `60` | Days of inactivity before labeling stale. |
| `days-until-close` | no | `7` | Days after stale before closing. |
| `stale-label` | no | `stale` | Label applied to stale items. |
| `exempt-labels` | no | `pinned,security,blocked` | Comma-separated labels to ignore. |

## License
MIT — free to use. Premium support via [Gumroad](https://kryptorious.gumroad.com/l/jbvet).
