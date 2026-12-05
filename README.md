# renovate-config

Renovate settings for every repository on this account. The Mend Renovate
app is installed on all repositories and reads `org-inherited-config.json`
from here, so a new repository needs no setup:

- No onboarding PR and no `renovate.json` required.
- Updates arrive every morning (before 09:00 Asia/Shanghai). Minor and patch
  updates come grouped in one PR; each major gets its own.
- Every update PR, majors and GitHub Actions included, is merged by
  Renovate once all of the PR's checks pass. A repository without any CI
  check gets PRs but no automatic merge, because nothing has verified them.

A repository can still add its own `renovate.json` to change something
locally (ignore a package, group differently); it is applied on top of
these defaults.
