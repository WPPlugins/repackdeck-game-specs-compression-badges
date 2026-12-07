=== RepackDeck Game Specs & Compression Badges ===
Contributors: jenishkumar88
Tags: gaming, pc games, specs, badges, widget
Requires at least: 6.0
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Embed live, lightweight PC, PS5, Xbox, and clean mobile game storage benchmark SVG badges and release list widgets via simple WordPress shortcodes.

== Description ==

RepackDeck Game Specs & Compression Badges lets gaming bloggers, hardware reviewers, and handheld PC communities embed live storage footprints, compression ratios, and release updates using two clean shortcodes:

* `[repackdeck_badge slug="cyberpunk-2077" style="repack"]` — Renders an auto-updating SVG shield from `/api/badge/{slug}` (`style` accepts `repack`, `savings`, `compression`, `deck`, `steamdeck`, `trainer`, `hltb`, or `safety`; set `link="true"` for an optional clickable link).
* `[repackdeck_releases platform="all" theme="dark" limit="8"]` — Renders a sandboxed, responsive iframe listing latest PC (`all`), PS5 PC ports (`ps5`), Xbox PC & recompile titles (`xbox`), or clean mobile games (`mobile`).

== External Services ==

This plugin connects to the public RepackDeck API (`https://repackdeck.com`) only when a page containing one of the shortcodes is viewed by a visitor:

* `https://repackdeck.com/api/badge/{slug}` — Fetches the requested SVG badge graphic.
* `https://repackdeck.com/api/widget/repacks` — Renders the live game release widget inside a sandboxed iframe.

No personal user data, cookies, or tracking identifiers are collected or transmitted by this plugin.
Terms and privacy information: `https://repackdeck.com/en/about`.

== Installation ==

1. Upload the `repackdeck-game-specs` folder to `/wp-content/plugins/` or install the ZIP file via Plugins -> Add New -> Upload Plugin.
2. Activate the plugin through the Plugins screen in WordPress.
3. Add `[repackdeck_badge slug="cyberpunk-2077"]` or `[repackdeck_releases]` inside any post or page.

== Changelog ==

= 1.0.0 =
* Initial public release supporting SVG badges and dark/light live release widgets.
