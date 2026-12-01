# KP Agent Ready

[![GitHub Issues](https://img.shields.io/github/issues/kpirnie/wpplugin-kp-agent-ready?style=for-the-badge&logo=github&color=006400&logoColor=white&labelColor=000)](https://github.com/kpirnie/wpplugin-kp-agent-ready/issues)
[![Last Commit](https://img.shields.io/github/last-commit/kpirnie/wpplugin-kp-agent-ready/main?style=for-the-badge&labelColor=000)](https://github.com/kpirnie/wpplugin-kp-agent-ready/commits/main)
[![MIT](https://img.shields.io/badge/License-MIT-orange.svg?style=for-the-badge&logo=opensourceinitiative&logoColor=white&labelColor=000)](LICENSE)

[![PHP](https://img.shields.io/badge/Min.%20php8.2-777BB4?logo=php&logoColor=white&style=for-the-badge&labelColor=000)](https://www.php.net/)
[![WordPress](https://img.shields.io/badge/Min.%20WP-6.8-3858e9?logo=wordpress&logoColor=white&style=for-the-badge&labelColor=000)](https://wordpress.org)
[![Kevin Pirnie](https://img.shields.io/badge/-KevinPirnie.com-000d2d?style=for-the-badge&labelColor=000&logoColor=white&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIxLjgiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+CiAgPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMTAiLz4KICA8ZWxsaXBzZSBjeD0iMTIiIGN5PSIxMiIgcng9IjQuNSIgcnk9IjEwIi8+CiAgPGxpbmUgeDE9IjIiIHkxPSIxMiIgeDI9IjIyIiB5Mj0iMTIiLz4KICA8bGluZSB4MT0iNC41IiB5MT0iNi41IiB4Mj0iMTkuNSIgeTI9IjYuNSIvPgogIDxsaW5lIHgxPSI0LjUiIHkxPSIxNy41IiB4Mj0iMTkuNSIgeTI9IjE3LjUiLz4KPC9zdmc+Cg==)](https://kevinpirnie.com/)

Make your WordPress site discoverable and usable by AI agents. Implements the emerging suite of agent-readiness standards — `.well-known` endpoints, `llms.txt`, WebMCP tools, RFC 8288 Link headers, Content Signals in `robots.txt`, and markdown content negotiation — all configurable from the WordPress admin.

WordPress serves the discovery endpoints when the web server forwards those requests to it. See the [plugin readme](source/readme.txt) for endpoint paths, feature settings, and troubleshooting.

## Requirements

* PHP 8.2 or higher
* WordPress 6.8 or higher
* Tested up to: WordPress 7.2
* Network activation is blocked

## Repository layout

Work happens in `source`. Nothing in `distribute` is edited by hand - it is regenerated in full on every build.

```
composer.json            the package definition
package.json             name, version and the build script
build.sh                 the build
source/                  everything that is worked on
    kp-agent-ready.php   the plugin bootstrap
    src/                 the namespaced classes
    uninstall.php
    readme.txt
    LICENSE
distribute/              the built plugin, committed, installable as-is
```

## Building

The build requires Bash, rsync, and WP-CLI with the i18n command.

```bash
./build.sh
```

`build.sh` wipes `distribute` and rebuilds it every time. It checks that the plugin header version, the `KP_AGENT_READY_VERSION` constant and the readme stable tag all agree, copies the PHP files, readme, and license, and generates `languages/kp-agent-ready.pot` with WP-CLI.

There are no translation files in `source`. The `.pot` is generated on each build and lives only in `distribute/languages`.

## Releasing

Tag the commit and push it. The release workflow stages `distribute` under the plugin slug, zips it, and publishes the zip on the tag.

```bash
git tag v1.2.08
git push origin v1.2.08
```

## Installing

Install the [release zip](https://github.com/kpirnie/wpplugin-kp-agent-ready/releases), or copy the contents of `distribute` into `wp-content/plugins/kp-agent-ready`. Activate the plugin and open **Settings → KP Agent Ready**. The API catalog, skills index, MCP server card, Link headers, Content Signals, Markdown negotiation, and WebMCP are available by default. OAuth discovery, OAuth protected resource metadata, and llms.txt generation are opt-in.

## Architecture

`Plugin` is a singleton. The bootstrap registers a PSR-4 autoloader over `src`, so there is no Composer dependency at runtime, then hands the option array to every module.

Everything under `src/Modules` extends `AbstractModule` and does its work through a single `register()` method that hooks into WordPress.

* `LinkHeaders` - RFC 8288 `Link` response headers on WordPress responses that run the `send_headers` hook
* `RobotsTxt` - Content Signals directives appended to the generated `robots.txt`
* `WellKnown` - the `/.well-known/*` discovery endpoints
* `MarkdownNegotiation` - serves markdown on singular WordPress views when the client explicitly prefers `text/markdown`
* `WebMCP` - registers and publishes search and navigation tools to browsers that implement `navigator.modelContext.provideContext()`
* `LlmsTxt` - writes `/llms.txt` and `/llms-full.txt` to the web root and keeps them current

`src/Settings/SettingsPage.php` is the admin screen. `src/Helpers/HtmlToMarkdown.php` is the stateless converter behind markdown negotiation.

## Data

All plugin settings live in one option key, `kp_agent_ready`. Activation registers no rewrite rules — the well-known endpoints dispatch off `REQUEST_URI` at `parse_request`, so there is nothing to flush.

`llms.txt` and `llms-full.txt` are physical files written to `ABSPATH`. When the filesystem refuses the write, the generated content is stored and surfaced in the admin so it can be placed manually.

Automatic file generation is available on single-site installations. Files from earlier versions and manually managed files are left in place unless the plugin has a record of writing that exact content. Review and remove or archive existing files before regenerating if you want the plugin to manage those paths.

## Coding standards

See [Contributing](CONTRIBUTING.md) for development setup and how to submit changes. Report security issues through the private channels in the [Security Policy](SECURITY.md).

Run Plugin Check against `distribute`, not `source` - the built tree is what ships.

## License

This project is licensed under the [MIT License](LICENSE).
