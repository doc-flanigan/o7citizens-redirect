# CLAUDE.md — o7citizens.com / o7citizen.gg redirects

## Project Overview
Both o7citizens.com and o7citizen.gg are alternate domains for the main
dayonecitizen.com site. This is a minimal Next.js project whose only job is to
301 redirect all traffic to o7citizen.com (which itself redirects to dayonecitizen.com).

## Quick Reference
```
Referral code:  STAR-GCQJ-N6NC
Enlist URL:     https://www.robertsspaceindustries.com/enlist?referral=STAR-GCQJ-N6NC
Hub:            https://dayonecitizen.com
Conventions:    E:\Claude Code\sc-portfolio\SHARED_CONVENTIONS.md
```

## Agentic Build Instructions
This is a simple one-agent task.

### Agent 1 — Scaffold & Redirect
- Initialize minimal Next.js 14 project (no Tailwind needed)
- Configure next.config.js with permanent redirects:
  ```js
  async redirects() {
    return [
      {
        source: '/:path*',
        destination: 'https://o7citizen.com/:path*',
        permanent: true,
      },
    ]
  }
  ```
- Add both domains in Vercel project settings:
    Primary: o7citizens.com
    Alias: o7citizen.gg
- Test: visiting o7citizens.com/glossary should redirect to
  o7citizen.com/glossary
- Confirm redirect works via `curl -I https://o7citizens.com`
- npm run build must pass

## Network Conventions
See `E:\Claude Code\sc-portfolio\SHARED_CONVENTIONS.md` for commit convention
and tech stack.
