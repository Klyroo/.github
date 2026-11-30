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
  <strong>Independent, composable .NET 10 &amp; .NET 11 libraries for Blazor and .NET MAUI Blazor Hybrid.</strong><br />
  <em>Build better. Compose freely.</em>
</p>

<p align="center">
  <a href="https://klyroo.xyz/">Website</a> &nbsp;&middot;&nbsp;
  <a href="https://klyroo.xyz/playground/">Interactive Playground</a> &nbsp;&middot;&nbsp;
  <a href="https://www.nuget.org/profiles/Klyroo">NuGet Packages</a> &nbsp;&middot;&nbsp;
  <a href="https://opensource.org/license/mit">MIT License</a>
</p>

---

Each library solves one problem, ships its own NuGet packages and versions, and works alone or with the others. Most
of them split into a `.Core` package with no UI dependency (usable in APIs, workers and NativeAOT apps) and a Blazor
package, which for the visual libraries is built on [Klyroo.UI](https://github.com/klyroo/klyroo-ui).

## Libraries

| Library | Docs | Description |
| :--- | :--- | :--- |
| [Klyroo.UI](https://github.com/klyroo/klyroo-ui) | [ui.klyroo.xyz](https://ui.klyroo.xyz/) | Accessible Blazor components for the web and .NET MAUI Blazor Hybrid, styled with Tailwind CSS v4 |
| [Klyroo.Query](https://github.com/klyroo/klyroo-query) | [query.klyroo.xyz](https://query.klyroo.xyz/) | Typed query model, URL state sync, and `IQueryable` / EF Core execution |
| [Klyroo.Table](https://github.com/klyroo/klyroo-table) | [table.klyroo.xyz](https://table.klyroo.xyz/) | Data lists with table and card-grid layouts, filters, selection and actions |
| [Klyroo.Form](https://github.com/klyroo/klyroo-form) | [form.klyroo.xyz](https://form.klyroo.xyz/) | Schema-driven forms, validation and wizards |
| [Klyroo.Dashboard](https://github.com/klyroo/klyroo-dashboard) | [dashboard.klyroo.xyz](https://dashboard.klyroo.xyz/) | Dashboard controller, filters and Blazor blocks: stats, gauges, charts, tables and feeds |
| [Klyroo.Display](https://github.com/klyroo/klyroo-display) | [display.klyroo.xyz](https://display.klyroo.xyz/) | Read-only display blocks, media player controls and file preview |
| [Klyroo.Spreadsheet](https://github.com/klyroo/klyroo-spreadsheet) | [spreadsheet.klyroo.xyz](https://spreadsheet.klyroo.xyz/) | Import wizard for CSV, TSV and Excel data, with column and value mapping |
| [Klyroo.Agent](https://github.com/klyroo/klyroo-agent) | [agent.klyroo.xyz](https://agent.klyroo.xyz/) | Bridge that lets AI agents read and act on Klyroo forms, dashboards and imports |
| [Klyroo.Hotkey](https://github.com/klyroo/klyroo-hotkey) | [hotkey.klyroo.xyz](https://hotkey.klyroo.xyz/) | NativeAOT-compatible .NET client for Hotkey cloud browsers, human handoffs and signed webhooks |
| [Klyroo.Stack](https://github.com/klyroo/klyroo-stack) | [klyroo.xyz](https://klyroo.xyz/) | Meta-package, MCP documentation server and `dotnet new` templates |

## Get started

Install the libraries you need, for example:

```bash
dotnet add package Klyroo.Form --prerelease
```

or everything at once with the meta-package:

```bash
dotnet add package Klyroo.Stack --prerelease
```

Try every library live in your browser at **[klyroo.xyz/playground](https://klyroo.xyz/playground/)**, or explore each
repository's documentation site for tutorials, guides, concepts and the full API reference.

## Contributing

Issues and pull requests are welcome in each repository. Read its `CONTRIBUTING.md` first, and report security
issues privately through the repository's security advisories, never in a public issue.

All Klyroo libraries are released under the [MIT License](https://opensource.org/license/mit).
