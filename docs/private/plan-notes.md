# Private plan notes

Not tracked by git (`docs/private/` is in `.gitignore`). These sections were split out of the public plan in `docs/phases/README.md` and `docs/metrics.md`.

## Baseline (recorded Oct 15, 2026)

Real users in production, excluding the maintainer and test accounts:

| User | Signed up | Collections | Bookmarks | Last save |
|---|---|---|---|---|
| A | yes | 0 | 0 | never (signed up, did nothing) |
| B | yes | 6 | 18 | Sep 24, 2026 |

Maintainer account (internal, excluded from all metrics): 4 collections, 10 bookmarks.

User B's saves: 9 on Sep 22, 7 on Sep 23, 2 on Sep 24, then none (21 days inactive as of Oct 15).

Reading:

- Activated users: 1 of 2. Retained users: 0. WAU: 0.
- User B's pattern (a burst of saves, a sharp drop, then nothing within 3 days) is typical of someone trying a tool and abandoning it. Saving meant typing the title and URL by hand, which is the friction Phase 0 removes.
- We only know about saves. We can't tell whether user B still opens the popup or opens bookmarks; nothing logs that yet (Phase 2 adds it).
- Effectively everything measured after launch comes from this plan, so the "before" numbers for any claim are: 2 users, 1 activated, 0 retained.

Resume framing: the starting point is effectively zero, so every user after launch comes from this plan. "Grew from 1 to [N] weekly active users" is a stronger and more honest line than a raw total.

## Active-user interview (week 1)

Invited by Oct 24, 2026; no reply yet. Send one short follow-up around Oct 29, then stop asking. If there's still no reply, the beta group (week 4) replaces this as the source of feedback. Questions: why save 18 links in three days? Why stop? Did you ever go back to find one?

To do:

- Mark the test accounts in production `isInternal` (Phase 2) or delete them, so they never count in metrics.
- Ask user B for a 15-minute chat about why they stopped (see below).

## Decision gate: Feb 13, 2027

Measured over the 4 weeks ending Feb 13, 2027 (six weeks after launch, so D30 for the launch cohort is complete).

### Keep investing

Only if **all** of these hold:

- At least 100 weekly active users
- D30 of at least 15% for the launch cohort
- At least 40% of weekly active users search every week
- At least 10 organic signups per week after the launch spike fades
- At least 5 unprompted feature requests or issues from people other than the maintainer

Next investments in that case: project-based organization, a full-page library view (as an extension page on the JWT API), bookmark import.

### Freeze

If **any** of these hold:

- Fewer than 30 weekly active users
- D30 below 8%
- Fewer than 20% of weekly active users search

Freezing means: README status "feature-complete, maintained"; monitors and Dependabot stay on; security fixes only.

### In between

Maintenance mode at about 2 hours a week, one more acquisition experiment (bookmark import is the best candidate), and a second review on **Mar 27, 2027**.

## Voult integration: not in this plan

Curate's auth today is `passport-local-mongoose` (salted PBKDF2 hashes in the user document) plus a custom JWT for the extension.

**Cost.** Moving to Voult needs existing password hashes imported (or every user forced to reset, which loses users), `chrome.identity.launchWebAuthFlow` with OAuth/PKCE in the extension, and a token exchange on the API. Roughly 20–30 hours if Voult already supports hash import and PKCE; 40+ hours if not.

**Risks.**

- Curate's uptime becomes the lower of the two projects' uptimes; an outage on either side locks users out.
- A security incident in Voult becomes a Curate incident.
- One maintainer is on call for both.

**When.** The benefit is mostly to Voult ("first production customer"). If Curate is frozen at the decision gate, do it as a Voult task on Voult's schedule, once Voult has its own staging environment and supports hash import.

## Resume outcomes

Placeholders only; fill in measured numbers, never estimates.

- Built and operate **Curate**, an open-source Chrome/Edge extension for saving and searching developer resources: **[N] weekly active users**, **[N] resources saved**, **[X]% D30 retention** among activated users.
- Designed a **MongoDB-backed job queue** (atomic leases, exponential backoff, dead-lettering, idempotent handlers) that extracts text and metadata from saved pages: **[X]% success rate**, **p95 [N]s** from save to searchable, **$0/month** infrastructure.
- Hardened server-side fetching of user-supplied URLs against **SSRF** (DNS-pinned connections, private-range blocking, per-hop redirect validation, size and time caps).
- Shipped **full-text search over [N] documents** with Atlas Search (weighted multi-field ranking, fuzzy matching, highlights): **p95 [N] ms**, guarded by a **[N]-query relevance regression suite**.
- Backfilled **[N] historical resources** with zero downtime using throttled, resumable migrations verified on staging first.
- Built an **isolated staging environment** (separate database, secrets, error tracking, email sandbox, staging extension build) and a CI/CD release process. Shipped **[N] production releases** and **[N] store updates**, with **[N] rollbacks**.
- Launched via Hacker News, dev.to and Reddit: **[N] installs → [N] signups → [N] activated users ([X]%)**.
