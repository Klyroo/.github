# Security Policy

This policy covers every Klyroo repository. When a repository has its own `SECURITY.md`, that file applies.

## Supported versions

The Klyroo libraries are in preview. Security fixes land on `main` and ship in the next release of the latest minor line; older previews are not patched.

Once a library reaches 1.0, its latest major version and the previous one receive security fixes.

## Reporting a vulnerability

**Do not open a public issue, discussion or pull request for a security problem.**

Report it through GitHub's private vulnerability reporting: open the **Security** tab of the repository concerned, then choose **Report a vulnerability**.

If that button is missing, or if you do not know which library is concerned, use the [private form of klyroo-stack](https://github.com/Klyroo/klyroo-stack/security/advisories/new) and name the package. The maintainers are the same.

Include what you can of the following, it speeds up the fix:

- the affected packages and versions, and the render mode or platform (Static SSR, Server, WebAssembly, MAUI);
- a description of the issue and its impact;
- the steps or a minimal project to reproduce it;
- any known mitigation.

## What happens next

1. A maintainer acknowledges the report and confirms whether it is accepted.
2. We work on a fix in a private fork and agree on a disclosure date with you.
3. We publish the fixed packages, then a GitHub Security Advisory that credits you, unless you prefer to stay anonymous.

## Scope

In scope: the code of the Klyroo repositories and the packages built from it. Out of scope: vulnerabilities of third-party dependencies that are already public (report them upstream), and the demo and documentation sites unless the issue comes from a Klyroo package.
