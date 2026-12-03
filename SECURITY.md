# Security policy

Helix apps are built to keep people's data on their own devices. If you find a way that data could leak, be altered or be reached by someone it should not, we want to know.

## Reporting a vulnerability

Please report it **privately**, not in a public issue:

1. Go to the **Security** tab of the repository concerned (for example [survix](https://github.com/org-helix/survix/security) or [netlix](https://github.com/org-helix/netlix/security)).
2. Choose **Report a vulnerability** and describe the problem: what an attacker could do, the steps to reproduce it, and the version and system you used.

Only the maintainers can see the report. We will acknowledge it within a week, keep you informed while we work on a fix, and credit you in the release notes if you wish.

## Supported versions

Fixes go into the latest release of each project. Please check that the problem still happens with the latest release before reporting it.

## Scope

In scope: the Helix apps and website, their file formats, and their build and release workflows.

Out of scope: problems in third-party services or libraries that are not specific to how Helix uses them (report those upstream), and the fact that downloads are not code-signed yet (already documented in each README).
