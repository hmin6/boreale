# #1 Choose the product name
Date: 2026-11-07
PR: #8

## What I did
Picked **Boreale** as the product name and recorded it in ADR 0001, after checking 13
candidates live. Added a starter CLAUDE.md and updated the README. Both repos are renamed after merge
(`aurora` → `boreale`, `aurora-archive` → `boreale-archive`).

## Why
"Aurora" was a working name that collides with other repos and apps. The name goes into
the package, the CLI, both repos and the site URL, so it had to be fixed before any code
exists.

## How it works
- Each name was checked the same way:
  - GitHub with `gh api repos/hmin6/<name>` (404 means free)
  - Vercel with `curl -sI https://<name>.vercel.app` (`X-Vercel-Error: DEPLOYMENT_NOT_FOUND`
    means free)
  - PyPI with `pypi.org/pypi/<name>/json` and `/simple/<name>/`
  - products with the App Store search API, Google Play search and web searches
- "Free" on Vercel is not the same as reserved: the subdomain is only claimed when the
  Vercel project is created. The PyPI name only matters if Boreale is ever published as a
  package, which nothing in the plan does, so it isn't reserved.
- Renaming a repo keeps scheduled workflows running: the archive's Snapshot workflow stayed
  active, and a manual run right after the rename committed normally.
- GitHub keeps redirects after a rename only as long as nobody creates a repo with the old
  name.

## Problems I hit
- **Auroracle**, a candidate from the plan, is already an App Store aurora forecast app.
  Glowcast is taken by two weather apps.
- Most short names fail on `.vercel.app` rather than on GitHub or PyPI.
- The plan doc lives outside the repo and can't be reached from here, so it's updated by hand.

## What I learned
What surprised me most was how few names survived live checks. Of 13 candidates, most
failed on `.vercel.app` rather than on GitHub, including every Italian name except Boreale,
and Auroracle, from my own plan, turned out to be an existing aurora app on the App Store.
Availability is something you check live, not something you assume. I also chose Boreale
over the recommended Viewline. It's harder to search for, so I handled that with a
pronunciation line and a tagline instead of picking the safer name.

Before the rename I expected the scheduled archive workflow or its bot commits to break.
They didn't: GitHub redirected the old URLs and the workflow kept running. What did need
changing were the names written inside the code and docs (the User-Agent, README,
pyproject), because a redirect doesn't rename anything. I also learned that the redirect
only lasts until someone creates a repo with the old name, so the old names must never be
reused, and that it's worth checking no run is in progress before renaming.

Keeping an issue open after its PR merged was new for me. The PR said "Part of #1" because
the scheduled-run check could only happen after merge, and the boxes are sign-offs, so I
verified the redirects and the manual run myself before ticking those boxes; you checked
the scheduled run. I also learned to set up attribution before the first commit of a new
repo, which is why I made this repo's first commit by hand, and that anything that must
survive between my two computers goes in CLAUDE.md or the issue, not in local memory.
