# ClawBuddy Dashboard

> AI-powered operations dashboard for Enspyre — built with [Lovable](https://lovable.dev)

## Overview

ClawBuddy is the Mission Control interface for Apollo (AI Chief of Operations) and the Enspyre team. It provides real-time visibility into:

- **Task Kanban** — backlog → in_progress → review → done pipeline
- **Agent Activity Feed** — live logs from autonomous agents
- **Revenue Ops Metrics** — opportunity pipeline, outreach tracking
- **Team Capacity** — workload across human + AI team members

## Architecture

```
Lovable (UI builder)
    ↓ native GitHub sync
ApolloIsOC/clawbuddy-dashboard (this repo)
    ↓ GitHub Actions CI
Production deployment
```

## Lovable → GitHub Sync

This repo is connected to a Lovable project. Changes made in the Lovable editor are automatically pushed here as commits. The sync uses Lovable's native GitHub integration:

1. Open Lovable project settings
2. Connect to GitHub → select `ApolloIsOC/clawbuddy-dashboard`
3. All saves in Lovable → commit + push to `main`

## Local Development

```bash
npm install
npm run dev
```

## Tech Stack

- React + TypeScript
- Tailwind CSS
- shadcn/ui components
- Lovable native sync

## Status

| Component | Status |
|-----------|--------|
| GitHub repo | ✅ Live |
| Lovable sync | ⏳ Awaiting Lovable project connection in UI |
| CI/CD | 🔜 Next phase |

## Connection Instructions (for Corn)

To complete the Lovable → GitHub sync:
1. Go to your Lovable project at [lovable.dev](https://lovable.dev)
2. Click **Settings** → **GitHub**
3. Authorize Lovable to access `ApolloIsOC`
4. Select repository: `ApolloIsOC/clawbuddy-dashboard`
5. Enable "Sync on save"

Once connected, every edit in Lovable will auto-commit here.
