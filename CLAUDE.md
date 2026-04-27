# CLAUDE.md — o7citizens.com / o7citizen.gg redirects

## Project Overview
Both o7citizens.com and o7citizen.gg are alternate domains for the main
o7citizen.com site. This is a minimal Next.js project whose only job is to
301 redirect all traffic to o7citizen.com.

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

## Commit Convention: feat/fix: [description]
