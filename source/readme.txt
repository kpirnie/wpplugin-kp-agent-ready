=== KP Agent Ready ===
Contributors: kevp75
Tags: ai, agents, mcp, well-known, markdown
Requires at least: 6.8
Tested up to: 7.2
Requires PHP: 8.2
Stable tag: 1.2.15
License: MIT
License URI: https://opensource.org/license/mit

Make your WordPress site discoverable and usable by AI agents via discovery metadata, WebMCP, and Markdown negotiation.

== Description ==

AI agents — tools like ChatGPT, Claude, Copilot, and the growing ecosystem of autonomous AI systems — are increasingly being pointed at websites to gather information, interact with APIs, and perform tasks on behalf of users. For a site to work well with these agents, it needs to speak the right language: publishing structured discovery files, declaring its capabilities, and responding to agent-specific requests in the right format.

**KP Agent Ready** handles all of that for your WordPress site. It implements the current set of agent-readiness standards and the broader AI agent ecosystem — through endpoints handled by WordPress, browser tools, and optional generated files. Everything is managed from a dedicated settings page in the WordPress admin.

= What It Does =

**RFC 8288 Link Response Headers**
When enabled, WordPress responses that run the send_headers hook include `Link` headers pointing agents to your API catalog, agent skills index, and MCP server card. This is how agents find your discovery documents without having to guess URLs.

**API Catalog — `/.well-known/api-catalog`**
Publishes a machine-readable catalog of your site's APIs in the `application/linkset+json` format defined by RFC 9727. Each entry in the catalog can point to an OpenAPI specification, human-readable documentation, and a health/status endpoint. If you have not configured any entries yet, the plugin serves a sensible fallback automatically so the endpoint is always valid.

**Agent Skills Index — `/.well-known/agent-skills/index.json`**
Publishes a skills discovery index per the Agent Skills Discovery RFC v0.2.0. This tells agents what your site can *do* — search your blog, browse your portfolio, submit a contact form, and so on.

Skills are built from three sources:

* **Blog articles** — a search skill and a browse skill, toggled with a single switch
* **Custom post types** — any public CPT registered on your site appears as a checkbox; tick it and it gets a browse skill pointing to its archive
* **Manual entries** — define any additional skill with a name, type, description, URL, and an optional sha256 digest

**MCP Server Card — `/.well-known/mcp/server-card.json`**
Publishes an MCP Server Card (SEP-1649) identifying your site to Model Context Protocol clients. Configurable name, version, description, transport endpoint, and a capability list. If you do not have an MCP server running yet, just leave the transport blank to publish a card without a transport endpoint.

**OAuth / OIDC Discovery — `/.well-known/openid-configuration` or `/.well-known/oauth-authorization-server`**
If your site exposes protected APIs that require authentication, this feature publishes the discovery metadata agents need to authenticate. Choose OpenID Connect Discovery 1.0 or RFC 8414 metadata in the settings. The plugin publishes metadata for an existing authorization server. Disabled by default — only enable it if you have the infrastructure in place.

**OAuth Protected Resource Metadata — `/.well-known/oauth-protected-resource`**
Complements the OAuth/OIDC feature by publishing RFC 9728 Protected Resource Metadata. Disabled by default.

**robots.txt Content Signals**
Appends Content Signals directives to the virtual `robots.txt` served by WordPress, declaring your preferences for how AI systems may use your content:

* **ai-train** — whether AI companies may use your content to train models
* **search** — whether search engines may index your content
* **ai-input** — whether AI retrieval systems (RAG) may use your content as input

**Markdown Negotiation**
On singular WordPress views, the plugin serves Markdown when the client explicitly accepts `text/markdown` with a nonzero preference at least as high as `text/html`. Requests that do not prefer Markdown continue through the normal WordPress response.

**WebMCP**
Adds a footer script that checks for and calls `navigator.modelContext.provideContext()`, exposing your site's key actions as tools to AI agents running in the browser. Built-in tools include blog search, portfolio navigation, and contact page navigation — each individually toggleable.

**llms.txt and llms-full.txt**
When enabled, generates physical `llms.txt` and `llms-full.txt` files in the WordPress installation directory per the [llmstxt.org](https://llmstxt.org) specification. These files give AI systems a structured, readable index of your site's content — who you are, what pages exist, and what your posts are about.

`llms.txt` contains your site header and a clean list of links by content type. `llms-full.txt` contains the same structure but expands each entry with an excerpt or truncated content block so AI systems can understand the content without fetching every URL.

WordPress cron handles automatic regeneration after eligible content is saved, its publish status changes, or plugin settings are saved. Generated listings use published content without post passwords. A manual Regenerate button is available in the llms.txt settings tab. If your host prevents direct file writes, the generated content is displayed in the admin as a copyable textarea so you can create the files manually.

Automatic file generation is available on single-site installations. Files from earlier versions and manually managed files are left in place unless the plugin has a record of writing that exact content. Review and remove or archive existing files before regenerating if you want the plugin to manage those paths.

Configurable options include a custom intro block, toggling pages and posts independently, selecting additional custom post types, setting the excerpt word limit for `llms-full.txt`, and defining optional additional links that appear under an `## Optional` section in both files.

= Developer Filters =

These filters let themes and other plugins extend the plugin's output without touching settings:

`kp_agent_skills` — add entries to the agent skills index:

    add_filter( 'kp_agent_skills', function ( array $skills ): array {
        $skills[] = [
            'name'        => 'my-skill',
            'type'        => 'api',
            'description' => 'Does something useful.',
            'url'         => 'https://yoursite.com/api/endpoint',
        ];
        return $skills;
    } );

`kp_webmcp_tools` — add tools to the WebMCP context:

    add_filter( 'kp_webmcp_tools', function ( array $tools ): array {
        // $tools is the PHP array that becomes the JS tools array
        return $tools;
    } );

`kp_agent_ready_llms_post_limit` — set the maximum posts queried per content type for each llms.txt generation run. The default is `-1` (unlimited). The second filter argument is the post type.

== Installation ==

1. Download the latest release zip from the [GitHub releases page](https://github.com/kpirnie/wpplugin-kp-agent-ready/releases).
2. In your WordPress admin, go to **Plugins → Add New Plugin → Upload Plugin**.
3. Upload the zip and click **Install Now**.
4. Click **Activate Plugin**.
5. Go to **Settings → KP Agent Ready** to configure what gets published.

= Manual (FTP / SSH) =

1. Unzip and upload the `kp-agent-ready` folder to `wp-content/plugins/`.
2. Activate the plugin from **Plugins → Installed Plugins**.
3. Go to **Settings → KP Agent Ready** to configure what gets published.

= Well-Known Routing =

The plugin matches discovery paths during WordPress request parsing. If an endpoint returns 404, check that the web server forwards that path to WordPress and that the requested feature is enabled. Saving Permalinks is unnecessary for these routes.

== Frequently Asked Questions ==

= Do I need to configure everything before the plugin does anything? =

The API catalog, agent skills index, and MCP server card are available after activation. Link headers, Content Signals, Markdown negotiation, WebMCP, and blog skills are enabled by default. Enable OAuth discovery, OAuth protected resource metadata, or llms.txt generation in the settings when needed.

= What is the `/.well-known/` directory? =

It is a reserved URL path (defined by RFC 8615) where internet standards place well-known resources — things like Let's Encrypt challenge files and increasingly AI agent discovery documents. The plugin serves these paths from WordPress without physical discovery files.

= I enabled OAuth/OIDC but I do not have an OAuth server — will anything break? =

The endpoint will serve whatever data you have entered in the settings, even if incomplete. Only enable this feature if you have a working OAuth or OIDC server — otherwise the metadata it publishes will be misleading to agents.

= Does this plugin work with WordPress multisite? =

Network activation is blocked. Activate the plugin individually on each site that needs it.

= Can I add custom agent skills or WebMCP tools from my theme or another plugin? =

Yes — see the Developer Filters section in the Description tab.

== Screenshots ==

1. Agent Skills Pull
2. Features Settings
3. API Catalog
4. Agent Skills
5. Content Signals
6. MCP Server Card
7. WebMCP
8. LLMS

== Changelog ==

= 1.2.15 =
* Update: Tested up to to WordPress 7.2.
* Update: Add the security policy, contributing guide, issue templates, pull request template, and funding links.
* Update: Switch the plugin and package metadata to the MIT License and refresh the README badges.
* Update: Correct documentation for feature defaults, discovery endpoints, Markdown negotiation, llms.txt generation, and the build process.
* Fix: Track ownership of generated llms.txt files so existing files managed outside the plugin are preserved.
* Fix: Remove plugin-managed llms.txt files when included content loses public access, generation is disabled, or the plugin is deactivated.
* Fix: Disable automatic llms.txt generation on multisite to prevent sites from overwriting shared files.
* Fix: Run Markdown negotiation after WordPress template redirects so redirect-based access checks can run first.
* Fix: Skip Markdown responses for previews, password-protected posts, and posts that are not publicly viewable. Send no-cache headers on Markdown responses.

= 1.2.08 =
* Fix: LLMS txt generation no longer posts password protected content
* Fix: br hard line breaks destroyed by trailing-whitespace normalization
* Fix: table rows emitted out of order when a cell carries rowspan
* Fix: table body rows dropped when tr elements sit outside tbody
* Fix: large-document markdown path aborted on HTML void elements
* Fix: unslash tab query var before sanitizing
* Fix: regenerate notice inserted server message as HTML
* Update: cache llms.txt post queries per run and expose a post limit filter
* Fix: markdown escaping missed backslash, link brackets, and angle brackets

= 1.1.99 =
* Verify: Wordpress Core 7.1 compliant
    * 7.2 compliance broke the "verified up to" on wordpress.org

= 1.1.98 =
* Verify: Wordpress Core 7.2 compliant
* Fix: Password-protected content leaking via markdown negotiation
* Fix: Vary: Accept missing on HTML responses
* Fix: Link headers now built from home_url()
* Fix: Version constant mismatch
* Fix: Multisite network-activation guard was a no-op
* Update: llms.txt regeneration deferred to cron
* Update: License to GPLv3 or later
* Update: wp_json_encode, FS_CHMOD_FILE, WP_Filesystem mtime
* Verify: Removed dead rewrite flushes and updater transient

= 1.1.88 =
* Update LlmsTxt module: Utilize wp_delete_file instead of unlink on plugin removal
* Verify: Wordpress Core 7.1 compliant

= 1.1.59 =
* Fix: Submenu Highlight
* Remove: Agent Ready from Submenu
* Fix: LLMS settings not showing
* Fix: LLMS generation
* Fix: Uninstall

= 1.1.47 =
* Fix: Markdown output
* Verified: Down to WP Core 6.2

= 1.1.39 = 
* Confirm: WordPress Core 7 compliance

= 1.1.37 =
* Update: Security on some settings
* New: Screenshots
* New: LLMS Generator

= 1.1.24 =
* Fix: Renamed all plugin defines, namespaces, filters, and JS object references from short `kp` prefix to `kpagre` to meet WordPress.org prefix length requirements
* Fix: Replaced `json_encode()` with `wp_json_encode()` in WellKnown respond()
* Fix: Replaced phpcs:ignore suppression in fieldRow() with proper `wp_kses()` escaping for constructed form HTML
* Fix: Externalized inline admin CSS and JS to physical asset files to resolve output escaping review flags
* Fix: Wrapped missing `sprintf()` description strings in `__()` for i18n compliance in WellKnown buildSkills()
* Fix: Added `esc_url_raw()` to MCP server card contact field output in WellKnown serveMcpCard()
* Fix: Removed stale `delete_option()` calls in uninstall.php for options that no longer exist

= 1.1.22 =
* Initial public release.
* RFC 8288 Link headers, API catalog, agent skills index, MCP server card, OAuth/OIDC discovery, OAuth protected resource, Content Signals robots.txt directives, Markdown negotiation, and WebMCP built-in tools.