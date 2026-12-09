# Security Policy

Gushu Browser is a privacy-focused browser, so security reports are very welcome.

## Supported versions

| Version | Supported |
|---|---|
| 0.1.x (latest `main`) | ✅ |
| Older builds | ❌ |

## Reporting a vulnerability

Please **don't open a public issue** for security problems.

Report privately through GitHub: go to the repository's **Security** tab and choose **Report a vulnerability**. Include:

- what the issue is and its impact
- steps to reproduce (a minimal page or script helps)
- the OS and Gushu Browser version you tested on

I'll acknowledge reports within 7 days, keep you updated while I work on a fix, and credit you in the release notes unless you'd rather stay anonymous.

## In scope

- Electron security: IPC handlers, preload bridges, context isolation, or anything that lets a web page reach Node.js or browser internals
- Privacy leaks: real IP, DNS or WebRTC leaks while the Tor toggle is on
- Isolation failures: data crossing between profiles, or Private windows persisting history, cookies or storage
- Ad/tracker blocker bypasses that let known trackers load while the shield is on
- Build and release integrity: the GitHub Actions workflow or installers

## Out of scope

- Bugs in Chromium or Electron themselves (please report those upstream)
- Browser fingerprinting while using the Tor toggle. Gushu routes traffic through Tor but is **not** Tor Browser and does not provide its anti-fingerprinting protections.
- Missing code signing / Apple notarization (a known limitation)
- Issues that need physical access to an unlocked machine

## Safe harbor

Good-faith research that follows this policy, stays on your own machine and accounts, and avoids harming other users is welcome. I won't pursue action against it.
