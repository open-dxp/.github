# Contributing to OpenDXP

These rules apply to every repository of OpenDXP. They keep the issues, the
[project board](https://github.com/orgs/open-dxp/projects/4) and the [roadmap](https://docs.opendxp.io/roadmap/) readable.

Never report a vulnerability in an issue. The [security page](https://docs.opendxp.io/security/) explains how to report it.

## Issues

The title says what has to change, in a few words, as you would write the commit:

- `Support PHP 8.6`
- `Require doctrine/doctrine-bundle ^3.0`
- `Workflow without label throws TypeError`

A bug title names the failure. Every other title starts with a verb. A title has no brackets and no prefix such as
`[Bug]:`. The label carries the kind of the issue, and the repository carries the package.

### Labels

| Label | Meaning |
|---|---|
| `bug` | Something does not work |
| `enhancement` | Improves something that exists |
| `new feature` | Adds something new |
| `documentation` | Changes the documentation only |
| `bc break` | Breaks backward compatibility |
| `security` | Fixes a vulnerability that has an advisory |
| `backlog` | Accepted, but not planned for a version yet |
| `pr welcome` | Not planned by the team. A pull request is welcome. |
| `no changelog` | Needs no entry in `CHANGELOG.md` |
| `php-platform-compat` | CI ignores the PHP requirement of the dependencies |

The issue templates set the first label. The maintainers set the rest.

### Milestones

The milestone is the release that ships the change, such as `1.6.0`. The maintainers set it. Every issue and pull
request with a milestone appears on the project board.

Work that spans several repositories has one parent issue in the repository where it starts. Each repository gets a
sub-issue with its own milestone.

## Pull requests

- The title follows the same rules as an issue title. The repository merges by squash, so the title becomes the commit.
- Every change adds an entry to `CHANGELOG.md`, as described in the
  [changelog rules](https://docs.opendxp.io/docs/core-framework/Contributing/Changelog/).
- A pull request needs a signed [CLA](https://github.com/open-dxp/opendxp/blob/1.x/CLA.md).
