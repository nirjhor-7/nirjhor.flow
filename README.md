# n\rjhor (`nirjhor.flow`)

> Personal digital garden & shrine of thoughts — written in Obsidian and published with [Quartz v4](https://quartz.jzhao.xyz/).

**Live Site:** [https://nirjhor-7.github.io/nirjhor.flow/](https://nirjhor-7.github.io/nirjhor.flow/)  
**RSS Feed:** [https://nirjhor-7.github.io/nirjhor.flow/index.xml](https://nirjhor-7.github.io/nirjhor.flow/index.xml)

## Overview

- **Authoring:** Notes live in `content/` as an Obsidian vault with `obsidian-git` configured for automatic and manual syncing.
- **Static Site:** Built with Quartz v4 (`quartz.config.ts`, `quartz.layout.ts`), featuring hard line-breaks preservation, RSS feed generation, and custom Open Graph branding (`n\rjhor`).
- **Deployment:** Automatically built and deployed to GitHub Pages via GitHub Actions on every push to `v4`.

## Local Usage

```bash
# Preview locally at http://localhost:8080
./sync.sh --preview

# Build static site into public/
./sync.sh --build

# Sync notes & push to GitHub (v4 + main)
git sync "your commit message"
```
