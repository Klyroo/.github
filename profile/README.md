<p align="center">
  <a href="https://klyroo.xyz/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./klyroo-wordmark-dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="./klyroo-wordmark-light.png" />
      <img alt="Klyroo" src="./klyroo-wordmark-light.png" width="320" />
    </picture>
  </a>
</p>

<p align="center">
  <strong>Independent, composable .NET 10 &amp; .NET 11 libraries for Blazor and .NET MAUI.</strong><br />
  <em>Build better. Compose freely.</em>
</p>

<p align="center">
  <a href="https://klyroo.xyz/">Website</a> &nbsp;&middot;&nbsp;
  <a href="https://klyroo.xyz/playground/">Interactive Playground</a> &nbsp;&middot;&nbsp;
  <a href="https://www.nuget.org/profiles/Klyroo">NuGet Packages</a> &nbsp;&middot;&nbsp;
  <a href="https://klyroo.xyz/discord/">Discord</a> &nbsp;&middot;&nbsp;
  <a href="https://github.com/Klyroo/klyroo-stack/issues/26">Roadmap to 1.0</a> &nbsp;&middot;&nbsp;
  <a href="https://opensource.org/license/mit">MIT License</a>
</p>

<p align="center">
  <a href="https://klyroo.xyz/playground/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./playground-dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="./playground-light.png" />
      <img alt="The Klyroo playground: one interactive page for each of nine libraries, running the real components in the browser" src="./playground-light.png" width="880" />
    </picture>
  </a>
</p>

---

Each library solves one problem, ships its own NuGet packages, and works alone or with the others. Most of them split into a `.Core` package with no UI dependency, which you can use in an API, a worker or a NativeAOT binary, and a Blazor package built on [Klyroo.UI](https://github.com/klyroo/klyroo-ui). The visual libraries also have native .NET MAUI views, so the same rules drive a web page and a native screen.

The [playground](https://klyroo.xyz/playground/) runs nine of the libraries in your browser on sample data, with the knobs on one side and the code that produces the result on the other.

## Pick a library by what you are building

| You are building | Start with |
| :--- | :--- |
| A design system for a Blazor web app or a MAUI Blazor Hybrid app | [Klyroo.UI](https://github.com/klyroo/klyroo-ui) |
| A list page with search, filters, sorting, paging and bulk actions | [Klyroo.Table](https://github.com/klyroo/klyroo-table) |
| Filtering, sorting and paging an `IQueryable` from an API, with no UI | [Klyroo.Query](https://github.com/klyroo/klyroo-query) |
| Forms bound to a C# model, with validation and multi-step wizards | [Klyroo.Form](https://github.com/klyroo/klyroo-form) |
| A dashboard of stats, charts and tables that share one set of filters | [Klyroo.Dashboard](https://github.com/klyroo/klyroo-dashboard) |
| A chart that mixes bars, lines and thresholds, on a page, in a native app or in an SVG file | [Klyroo.Charts](https://github.com/klyroo/klyroo-charts) |
| An import screen for CSV, TSV, Excel or pasted rows | [Klyroo.Spreadsheet](https://github.com/klyroo/klyroo-spreadsheet) |
| Code blocks, secrets, file lists, previews and media players | [Klyroo.Display](https://github.com/klyroo/klyroo-display) |
| An app that shows changes at once, follows live queries and works offline | [Klyroo.DB](https://github.com/klyroo/klyroo-db) |
| An AI assistant that reads and fills your forms, dashboards and imports | [Klyroo.Agent](https://github.com/klyroo/klyroo-agent) |
| Cloud browsers, human handoffs and signed webhooks from a .NET backend | [Klyroo.Hotkey](https://github.com/klyroo/klyroo-hotkey) |
| A new app with the main libraries already wired, or a coding agent that knows the API | [Klyroo.Stack](https://github.com/klyroo/klyroo-stack) |

## Libraries

| Library | Docs | Description |
| :--- | :--- | :--- |
| [Klyroo.UI](https://github.com/klyroo/klyroo-ui) | [ui.klyroo.xyz](https://ui.klyroo.xyz/) | Accessible Blazor components for the web and .NET MAUI Blazor Hybrid, styled with Tailwind CSS v4 |
| [Klyroo.Query](https://github.com/klyroo/klyroo-query) | [query.klyroo.xyz](https://query.klyroo.xyz/) | Typed query model, URL state sync, and `IQueryable` / EF Core execution |
| [Klyroo.Table](https://github.com/klyroo/klyroo-table) | [table.klyroo.xyz](https://table.klyroo.xyz/) | Data lists with table and card-grid layouts, filters, selection and actions |
| [Klyroo.Form](https://github.com/klyroo/klyroo-form) | [form.klyroo.xyz](https://form.klyroo.xyz/) | Schema-driven forms, validation and wizards |
| [Klyroo.Dashboard](https://github.com/klyroo/klyroo-dashboard) | [dashboard.klyroo.xyz](https://dashboard.klyroo.xyz/) | Dashboard controller, filters and Blazor blocks: stats, gauges, charts, tables and feeds |
| [Klyroo.Charts](https://github.com/klyroo/klyroo-charts) \* | [docs](https://github.com/klyroo/klyroo-charts/tree/main/docs) | Charts composed from typed marks and scales, drawn by one definition in Blazor, native .NET MAUI and SVG files |
| [Klyroo.Display](https://github.com/klyroo/klyroo-display) | [display.klyroo.xyz](https://display.klyroo.xyz/) | Code highlighting, secret and file list components, media player controls and file preview |
| [Klyroo.Spreadsheet](https://github.com/klyroo/klyroo-spreadsheet) | [spreadsheet.klyroo.xyz](https://spreadsheet.klyroo.xyz/) | Import wizard for CSV, TSV, Excel and pasted data, with column and value mapping |
| [Klyroo.DB](https://github.com/klyroo/klyroo-db) \* | [db.klyroo.xyz](https://db.klyroo.xyz/) | Client database: typed collections, live LINQ queries, optimistic writes and an offline outbox |
| [Klyroo.Agent](https://github.com/klyroo/klyroo-agent) | [agent.klyroo.xyz](https://agent.klyroo.xyz/) | Bridge that lets AI agents read and act on Klyroo forms, dashboards and imports |
| [Klyroo.Hotkey](https://github.com/klyroo/klyroo-hotkey) | [hotkey.klyroo.xyz](https://hotkey.klyroo.xyz/) | NativeAOT-compatible .NET client for Hotkey cloud browsers, human handoffs and signed webhooks |
| [Klyroo.Stack](https://github.com/klyroo/klyroo-stack) | [klyroo.xyz](https://klyroo.xyz/) | Meta-package, MCP documentation server and `dotnet new` templates |

\* New: the source is public, and the packages are not on NuGet yet.

The packages are in preview. Klyroo.UI, Query, Table and Form are the first to reach 1.0: the [roadmap](https://github.com/Klyroo/klyroo-stack/issues/26) has the dates, and it is the place to say what should change before their API freezes.

## Get started

Install the libraries you need, for example:

```bash
dotnet add package Klyroo.Form --prerelease
```

or eight of them at once with the meta-package (UI, Query, Table, Form, Dashboard, Display, Spreadsheet and Agent):

```bash
dotnet add package Klyroo.Stack --prerelease
```

or start a new app from a template:

```bash
dotnet new install Klyroo.Templates --prerelease
dotnet new klyroo-saas -n MyShop
```

Each library has its own documentation, with a tutorial, task-oriented guides, the concepts behind the library and the full API reference.

## Contributing

Klyroo is built in the open, and every repository welcomes contributions, from a clearer sentence in a guide to a new component.

- **Look for a [good first issue](https://github.com/search?q=org%3AKlyroo+label%3A%22good+first+issue%22+state%3Aopen&type=issues).** Each one names the files to touch and how to check the result. If none is open, ask on [Discord](https://klyroo.xyz/discord/).
- **Review a translation.** The libraries with a user interface ship their texts in 12 locales, and only English, French and, in most of them, German are marked as reviewed. A native speaker's review of one language is a complete pull request.
- **Improve the docs.** Every page of the documentation sites has an "Edit this page" link to its Markdown file.
- **Ask, propose or answer** on [Discord](https://klyroo.xyz/discord/) or in the Discussions of each repository.

Each repository's `CONTRIBUTING.md` takes you from a fresh clone to an open pull request, with a map of the code. The [general guide](https://github.com/Klyroo/.github/blob/main/CONTRIBUTING.md) has what is common to all of them. Report security issues privately, as the [security policy](https://github.com/Klyroo/.github/blob/main/SECURITY.md) explains, never in a public issue.

All Klyroo libraries are released under the [MIT License](https://opensource.org/license/mit).
