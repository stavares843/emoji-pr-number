# emoji-pr-number

<p align="center">
   <a href="/LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg?style=flat" /></a>
</p>

A GitHub Action that adds an emoji reaction to a pull request when it hits a milestone number, like PR 1000 or PR 10000.

<img width="521" alt="A hooray reaction added by github-actions to pull request 10000" src="https://user-images.githubusercontent.com/29093946/207176909-e9cd7360-a66c-4fbc-ada1-f65042f9c8f7.png">

## Usage

Add `.github/workflows/emoji-pr-number.yml` to your repo:

```yaml
name: Emoji PR number

on:
  pull_request_target:
    types: [opened]

permissions:
  pull-requests: write

jobs:
  react:
    # Optional: skip starting a runner for other PRs. Keep in sync with `numbers`.
    if: github.event.pull_request.number == 1000 || github.event.pull_request.number == 10000
    runs-on: ubuntu-latest
    steps:
      - uses: stavares843/emoji-pr-number@main
        with:
          numbers: "1000,10000"
          reaction: hooray
```

If you use `every`, drop the job level `if:` (or widen it), since expressions can't do modulo.

## Inputs

| Name | Default | Description |
| --- | --- | --- |
| `numbers` | `1000,10000` | Comma separated list of PR numbers to celebrate. |
| `every` | empty | Also celebrate every multiple of this number, for example `500`. Empty means off. |
| `reaction` | `hooray` | One of `+1`, `-1`, `laugh`, `confused`, `heart`, `hooray`, `rocket`, `eyes`. |
| `github-token` | `${{ github.token }}` | Token used to add the reaction. Needs pull requests write access. |

## Outputs

| Name | Description |
| --- | --- |
| `matched` | `true` if the PR number matched and the reaction was added, otherwise `false`. |

## Notes

- **Token permissions.** Many repos and orgs default `GITHUB_TOKEN` to read only. Without `permissions: pull-requests: write` the API call fails with 403, and the action fails the job instead of passing silently.
- **Forks.** On the `pull_request` event, PRs from forks get a read only token, so the reaction can't be added. `pull_request_target` runs in the context of the base repo with the permissions you grant, so it works for fork PRs too.
- **Why `pull_request_target` is safe here.** The risk with `pull_request_target` is checking out and running code from the PR with a write token. This action does neither: it only reads the PR number from the event payload and calls the API. Don't add a checkout of the PR head to the same job.
- Inputs are passed to the script through environment variables, never interpolated into shell code.

## Development

`bash tests/run.sh` runs the action script against the sample events in `tests/events/` with a fake `gh`, so no API calls are made. CI also runs shellcheck and actionlint.

## License

[MIT](LICENSE)
