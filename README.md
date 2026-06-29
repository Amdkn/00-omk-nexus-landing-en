# Nexus — Agentic Governance (EN) | OMK Services

Static landing page (EN) for the Nexus holding of OMK Services. Self-contained HTML + inline SVG, served by Vercel as-is.

## Local preview

```bash
npx serve .
# → http://localhost:3000
```

## Deploy (gated A0)

```bash
git init && git add . && git commit -m "feat: Nexus EN landing (static, single-file)"
gh repo create omk-services/00-omk-nexus-landing-en --public --source=. --remote=origin --push
vercel --prod   # account = omk-services (popup Credential Manager)
```

## Architecture

- 100% static — no build step, no serverless function.
- Dark theme: `#0A0E16` (background) + `#C8A55C` (gold accent).
- Single `index.html` (628 KB) = HTML + inline CSS + inline SVG.

## Sister

- FR landing: `omk-services/00-omk-nexus-landing-page` (deployed at `omk-nexus-landing-page.vercel.app`).
- Canon: `ASpace_OS_V2/_SPECS/ADR/L2_Business_OS/ADR-ICP-NEXUS-001_*.md`.
- Plan L2: `~/.claude/plans/plan-L2-business-os.md`.