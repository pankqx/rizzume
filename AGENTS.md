# AGENTS.md: Rizzume — resumes with rizz

Instructions for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. People can read it too.

## What this is
A free, offline resume builder that types like LaTeX and edits like a note: auto-fit to one page, real vector PDF, `.tex` export, job match and proof marks.

## Stack
Vite + vanilla JavaScript, `pdf-lib`/`pdfjs-dist`. No framework, no backend.

## Run it
```bash
npm install
npm run dev      # http://localhost:5173
npm run build
npm test         # end-to-end editing tests in installed Chrome
```

## Deploy
Push to `main`; `.github/workflows/deploy.yml` publishes to GitHub Pages.

## Layout
- `.github/`: GitHub Actions (build / deploy)
- `dev/`: development helpers
- `public/`: static files copied as-is
- `src/`: application source
- `tests/`: automated tests

## Project rules
- Screen and PDF come from one layout. Never draw the PDF from a separate layout.
- Resume content never leaves the browser; only the two visit counters are sent.

## Owner rules (same in every one of Pankaj's repos)

### Git identity: hard rule
- Author every commit as the owner only:
  ```bash
  git config user.name "Pankaj"
  git config user.email "pankqx@gmail.com"
  ```
- Never commit with `17rhytms@gmail.com` or any other email.
- No `Co-Authored-By` lines, no "Generated with ..." lines, no AI or tool names and no session links in commit messages, PR titles or PR descriptions.
- Small commits with plain messages that say what changed. Never push a broken build to `main`.

### Safety
- Never commit secrets: `.env` files, API keys, tokens, service-role keys, passwords. Keep `.env.example` (if any) up to date with the names only.
- Do not commit `node_modules/`, build output, caches or editor junk.
- Do not add a dependency without saying what it does and why it is needed.

### Working with Pankaj
- Pankaj rebuilds and extends these projects himself with his private build guides. When he asks how something works or asks for help with a step, explain it in plain English and give a hint first. Write the full solution only when he asks for it.
- Prefer readable code over clever code. Add a short comment where the reason is not obvious.
- Update the README when setup or behaviour changes.
