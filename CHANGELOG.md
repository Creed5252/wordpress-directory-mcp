# Changelog

## 1.3.0 (2026-12-08)
- Plains Pitch (plainspitch.com: Kansas, Nebraska, Oklahoma, the Dakotas and the Kansas City metro) added as a regional site, to the network server's site list, the `about` network links, and `list-sites`.
- Network server description now names all six regions instead of "the western United States".
- Registry examples: `server-pl.json` added; `server-pn.json` description updated to 1,300+ clubs in six regions.

## 1.2.0 (2026-11-25)
- `pn_feed_extra_tools` filter so add-on plugins (Tournament Scout, Tryout Scout, Camp Scout) can append their tools to the server.
- The network server also offers `search-guides`, `get-page` and `whats-new`.
- Page text keeps link targets as "text (URL)" so agents can follow and cite them; excerpts drop them.

## 1.1.2 (2026-11-19)
- Every tool input now has a plain description (what it matches, examples, defaults).
- Registry listings carry an icon and a link to this repository.
- Tool labels on the network server: no more "the The Pitch Network" or "About The Pitch Network and The Pitch Network".
- Design note rewritten from Colin Reed's dictation (draft, awaiting his read-through).

## 1.1.1 (2026-11-19)
- `find-clubs` area filter understands US state names ("Colorado" matches "Denver, CO").
- Session log records each connection once.

## 1.1.0 (2026-11-19)
- Network mode for pitchnetwork.org: one server across all regions, fed by each site's public export with caching and last-good fallback.
- `list-sites` tool on the network server.
- Call log without IP addresses, `wp pn-feed stats`, 180-day retention.
- Public export endpoint `/wp-json/pitch/v1/clubs-export` on regional sites.

## 1.0.0 (2026-11-19)
- First release on five regional sites: `find-clubs`, `list-areas`, `search-guides`, `get-page`, `whats-new`, `about`.
- Default adapter server off, no-role agent account, public fields only, canonical-only pages, rate limit.
