# Fixes in this fork

Fork of quequiere/perplexity-web-mcp carrying the working fix for the v1.1.1 search bug reported upstream in issue #8: stock `dist/search.js` hardcodes the composer selector `#ask-input`, which Perplexity's current UI no longer has, so every search times out.

## The working version

The folder `patched-dist/` holds drop-in replacements for the npm package's built files — the exact files in daily use on four installs since Nov 30, 2026:

| File | Replaces | SHA-256 |
|---|---|---|
| patched-dist/search.js | node_modules/perplexity-web-mcp/dist/search.js | be7cf29192b58bb574e266d5c11c43efd40784cba9072d6c5a5b8bf57be71dc0 |
| patched-dist/index.js | node_modules/perplexity-web-mcp/dist/index.js | 1e6150ea33aa42033548fab25f0ac39e83703ae99e984cc71dc4169f63eb82cc |

To use: install perplexity-web-mcp@1.1.1 from npm as usual, then copy these two files over the package's dist/search.js and dist/index.js. (Any reinstall from npm restores the broken stock files — re-copy afterwards.)

## What the patch changes

1. Composer located as `div[contenteditable="true"][data-lexical-editor="true"]` (the Lexical editor) instead of `#ask-input`.
2. Query entered with keyboard typing (`keyboard.type`) instead of `.fill()`.
3. Answer extracted from the `div.prose` answer block, with a settle-wait and a raw-text fallback; citations included.
4. `search` results now include the thread URL, and a `continue_thread` tool is added (posts a follow-up into an existing Perplexity thread by URL) — a feature addition on top of the bug fix.

Verified: live search passed Nov 30, 2026 against the current perplexity.ai UI; thread continuation live-tested Dec 1, 2026.

Note: upstream is TypeScript source; these are the built dist files from the published v1.1.1 package with the patch applied — the same fix offered upstream as a PR in source form.
