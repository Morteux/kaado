# Kaado — project rules

Type: **web** (`~/.claude/workflows/web.md`). This file holds only what differs from that file and from
`~/.claude/CLAUDE.md`.

Quiz site for kana and kanji.

## Project specifics

- Static site: plain HTML, CSS and JavaScript, no build step and no packages.
- Production is `main`: Vercel and GitHub Pages both deploy from it. Work on `dev`.
- No design document (owner, 2026-12-23): bunshido-web will replace this site. Do not create `docs/DDW.md`.
- Pages: `index.html`. Code in `js/` (`start.js`, `quiz.js`), data in `json/*.js`.
- jQuery comes from a CDN; WanaKana is copied in `js/wanakana.min.js`.


## Tests

There are no automated tests (owner, 2026-12-23). In their place:

- Related check: `node --check <changed .js file>`, and open the changed page through a local server
  (`python -m http.server`) looking for console errors.
- Full check (Bash): `for f in js/*.js json/*.js; do node --check "$f" || exit 1; done`, and open every page the same way.
