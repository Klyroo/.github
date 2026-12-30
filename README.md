# Klyroo/.github

The public face and the shared defaults of the [Klyroo organization](https://github.com/Klyroo). There is no library here: the code lives in the repositories listed on the [organization page](https://github.com/Klyroo).

| Path | What it does |
| :--- | :--- |
| [`profile/README.md`](profile/README.md) | The page shown at [github.com/Klyroo](https://github.com/Klyroo), with its images |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to contribute to any Klyroo repository |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | The rules of every Klyroo space |
| [`SECURITY.md`](SECURITY.md) | How to report a vulnerability in private |
| [`SUPPORT.md`](SUPPORT.md) | Where to ask a question |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | The issue forms: bug, feature, documentation |
| [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | The pull request template |

## How the defaults work

GitHub uses a file of this repository in every public Klyroo repository that does not have its own ([GitHub documentation](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)). Three things follow:

- **The file of a repository always wins.** The libraries have their own contributing guide, security policy, code of conduct and templates, with the details of that library. `SUPPORT.md` exists only here, so it applies everywhere.
- **Issue forms are all or nothing.** A repository with one file in its own `.github/ISSUE_TEMPLATE/` gets none of the forms here.
- **Links must be absolute.** These files are shown in other repositories, where a relative link would point to a file that does not exist. This README is the exception, since it is only shown here.

A license is never inherited: each repository needs its own `LICENSE`.

## When a library is added

1. Add it to both tables of [`profile/README.md`](profile/README.md).
2. Link its documentation site only once it answers over HTTPS, and say so if its packages are not on NuGet yet.
3. Add its name to the package list of the [bug form](.github/ISSUE_TEMPLATE/bug_report.yml).

## License

[MIT](LICENSE)
