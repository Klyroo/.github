# Contributing to Klyroo

Thanks for helping build Klyroo. Klyroo is a family of independent repositories, each with its own issues, tests and documentation, so a change usually belongs to exactly one of them.

**Each library has its own `CONTRIBUTING.md`**, with its setup, the map of its code and its tests. Read that one before you write code. This page holds what is common to all of them.

## Find the right repository

The [organization page](https://github.com/Klyroo) lists the libraries and what each one does. If you are not sure, open a discussion in [klyroo-stack](https://github.com/Klyroo/klyroo-stack/discussions): it is the hub of the family, and also holds the templates, the documentation sites and the playground.

## Ways to contribute

- **Fix a small problem.** Look for an open [good first issue](https://github.com/search?q=org%3AKlyroo+label%3A%22good+first+issue%22+state%3Aopen&type=issues). If there is none, ask on [Discord](https://klyroo.xyz/discord/).
- **Improve the docs.** Every page of the documentation sites has an "Edit this page" link to its Markdown file.
- **Review a translation.** The contributing guides of [klyroo-ui](https://github.com/Klyroo/klyroo-ui/blob/main/CONTRIBUTING.md), [klyroo-table](https://github.com/Klyroo/klyroo-table/blob/main/CONTRIBUTING.md) and [klyroo-form](https://github.com/Klyroo/klyroo-form/blob/main/CONTRIBUTING.md) say which locales still wait for a native speaker.
- **Give feedback on the API before 1.0.** The [roadmap](https://github.com/Klyroo/klyroo-stack/issues/26) has the dates.
- **Help someone else** on [Discord](https://klyroo.xyz/discord/) or in Discussions.

For anything larger than a bug fix, open an issue or a discussion first, so the design is agreed before you write code.

## Set up

You need the .NET 11 SDK. Many repositories reference their siblings by relative path (`../klyroo-ui`), so clone them into the same parent folder. The contributing guide of each repository names the ones it needs.

## Open a pull request

1. Fork the repository and branch from `main`: `feat/<short-topic>`, `fix/<short-topic>`, `docs/<short-topic>`.
2. Make one change per pull request, with a test. A bug fix comes with a test that fails without it.
3. Give the pull request a [Conventional Commit](https://www.conventionalcommits.org/) title, such as `fix(table): keep the selection after a sort`. Pull requests are squash-merged, so the title becomes the commit message.
4. Update the documentation, and `CHANGELOG.md` for a change that users can see.
5. Fill in the template. A draft is a good way to ask for early feedback.

A maintainer reviews every pull request. Push new commits instead of force-pushing during the review, so the reviewer can see what changed.

## Questions, security and conduct

- Questions: [where to get help](https://github.com/Klyroo/.github/blob/main/SUPPORT.md).
- Vulnerabilities: never in a public issue. Follow the [security policy](https://github.com/Klyroo/.github/blob/main/SECURITY.md).
- Everyone who takes part follows the [Code of Conduct](https://github.com/Klyroo/.github/blob/main/CODE_OF_CONDUCT.md).

By contributing, you agree that your contribution is released under the license of the repository, which is [MIT](https://opensource.org/license/mit) for every Klyroo library.
