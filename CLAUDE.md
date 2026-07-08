# CLAUDE.md

Guidelines for working in this repo. Kept deliberately short: only rules that
change how you *act*, plus context you can't get by reading the code. Litmus
test for any new line — "would removing this cause a mistake you couldn't
recover from?" If not, leave it out.

## How to act (the 4 lines)
1. Don't assume. Don't hide confusion. Surface tradeoffs before implementing.
2. Minimum code that solves the problem. Nothing speculative.
3. Touch only what you must. Clean up only your own mess.
4. Define success criteria, then loop until verified.

## Commands
- Test: `.venv/Scripts/python.exe -m pytest` (testpaths = `tests/`)
- Run: `.venv/Scripts/python.exe clean_mhtml_article.py INPUT.mhtml [OUTPUT.html] [--download-missing] [--force]`
- Dev deps: `.venv/Scripts/python.exe -m pip install -r requirements-dev.txt`
- `bs4` only exists inside `.venv` — use it, not a bare `python`/`pytest`.
- No linter is configured; pytest is the gate.

## Success criteria (line 4, concretely)
A change is "done" only when `pytest` is green. For a bug fix, first add a
failing test that reproduces it, then make it pass. Don't report success on a
behavior change that isn't covered by a test.

## Security invariants — never relax these to make an image embed
These guards are load-bearing, not incidental:
- SSRF guard (`_url_targets_blocked_host`): never fetch a host that resolves to a
  private / loopback / link-local / reserved address.
- MIME allowlist (`_ALLOWED_IMAGE_MIMES`) + magic-byte check (`detect_image_mime`):
  only embed bytes that prove to be a known image type. `None` means "do not
  embed; keep the original URL" — preserve that contract everywhere.
- A blocked or failed image keeping its original `src` is correct behavior, not a bug.

## Conventions the code won't tell you
- Single-module CLI: all logic lives in `clean_mhtml_article.py`. Don't split it
  into a package unless asked.
- Input `.mhtml` is opened read-only and never modified. Output is a brand-new
  standalone HTML document with its own embedded stylesheet.
- Noise-class matching is whole-token against the curated `_NOISE_EXACT_TOKENS`
  set ON PURPOSE. Do NOT switch to substring/prefix matching — it would strip
  legitimate classes like `authoritative-source` or `subscriber-only-content`.
- `_find_article_root` tries strategies in priority order (platform markers →
  `<article>` → content-class regex → `<main>` → largest `<div>`). Add new
  platform detectors near the top; don't reorder existing ones blindly.

## Known gaps (don't "rediscover" these)
- Interactive/structural/tangential chrome is stripped via `_CHROME_TAGS`
  (incl. `<aside>` newsletter/promo boxes); `_canonical_title` drops a
  site/byline suffix when the body `<h1>` is a separator-bounded prefix of
  `<title>`. Verified clean across VentureBeat + Medium.
- A page may still emit multiple `<h1>`s when it authors *section headings* as
  `<h1>` (e.g. "Conclusion", "References") — that is correct, not a bug.
- When a page's own `<h1>` differs in wording from its `<title>` (not just a
  suffix), the `<title>` suffix is kept; not safely dedupable. Rare, cosmetic.
