# Stale Bot — Keep Your Repo Clean

Auto-close stale issues and pull requests after a configurable inactivity period.

## Quick Start

```yaml
name: Stale Management
on:
  schedule:
    - cron: '0 0 * * *'

jobs:
  stale:
    runs-on: ubuntu-latest
    steps:
      - uses: CodeGero/stale-bot@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          days-until-stale: 60
          days-until-close: 7
```

## Premium
Analytics dashboard, custom rules per label, Slack notifications — https://kryptorious.gumroad.com/l/jbvet

MIT License
