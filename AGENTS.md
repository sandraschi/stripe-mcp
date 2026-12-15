# AGENTS.md — Local Instructions for stripe-mcp

**Repo Role:** FastMCP 3.4+ server & SOTA React webapp for Stripe payment operations, billing support, subscription analytics, and Austrian/EU tax compliance (VAT & BAO).

## Quick Reference

- **Parent Standard:** `D:\Dev\repos\mcp-central-docs\standards\AGENTS.md`
- **Backend Port:** `11165` (`REST /api`, `FastMCP /mcp`, `Webhooks`)
- **Frontend Port:** `11166` (`Vite React webapp`)
- **Python runner:** `C:\Users\sandr\.local\bin\uv.exe run python`
- **Start command:** `.\start.ps1` or `start.bat`

## Key Architecture

- `src/stripe_mcp/server.py`: FastMCP 3.4+ server entrypoint & uvicorn ASGI app
- `src/stripe_mcp/config.py`: Environment settings (Stripe credentials, mode, tax defaults)
- `src/stripe_mcp/austria_tax.py`: Austrian VAT calculation (20%, 10%, 13%), EU ATU VAT verification, and BAO invoice retention compliance
- `src/stripe_mcp/tools/`: Portmanteau tools for Customers, Subscriptions, Payments, Checkout, Analytics, and Prefab UI cards
- `webapp/`: React + Vite + Tailwind dark mode dashboard with catch-them-all pages, mock-until-onboarded state, and LLM store

## Build & Test

```powershell
uv sync
uv run pytest
just ci
```


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
