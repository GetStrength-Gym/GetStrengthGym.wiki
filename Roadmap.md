> **Last updated: 2026-11-08.** Timing and the ideas at the bottom can change. This page
> doesn't change the agreed scope or support terms in the
> [requirements](https://github.com/GetStrength-Gym/GetStrengthGym/blob/main/docs/requirements.md).
> The launch date will be agreed with the gym.

What's done, what we're working on now, and what comes next for the new GetStrength Gym
website. For how the site is built, see the
[README](https://github.com/GetStrength-Gym/GetStrengthGym#readme).

| Status | Meaning |
|---|---|
| ✅ Done | Finished, with a merged PR or a recorded decision |
| 🏃 Now | Being worked on |
| ⏳ Waiting | Needs content or a decision from the gym first |
| ⏭️ Next | Starts when the work before it is done |
| 💤 Later | After launch, or not scheduled yet |

## At a glance

```mermaid
flowchart LR
  M1["1. Foundations<br/>✅ Done"] --> M2["2. Pages<br/>✅ Done"] --> M3["3. Content and features<br/>🏃 Now"]
  M3 --> M4["4. Launch readiness<br/>⏭️ Next"] --> M5["5. Launch<br/>⏭️ Next, date to be agreed"] --> M6["6. Handover and support<br/>💤 Later"]
  classDef done fill:#d1fae5,stroke:#047857,color:#052e16
  classDef now fill:#fef3c7,stroke:#b45309,color:#451a03
  classDef next fill:#dbeafe,stroke:#1d4ed8,color:#172554
  classDef later fill:#f3f4f6,stroke:#6b7280,color:#111827
  class M1,M2 done
  class M3 now
  class M4,M5 next
  class M6 later
```

**Launch date:** to be agreed with the gym once the content, the launch checks and the gym's
approval are complete. Moving the domain without breaking the gym's email matters more than a
fixed date.

## 1. Foundations

**✅ Done** · September – October 2026

- ✅ Audited the old site and decided to build a new one rather than repair it ([ADR-001](https://github.com/GetStrength-Gym/GetStrengthGym/blob/main/docs/context/decisions/ADR-001-static-site-architecture.md))
- ✅ Agreed what we're building and the quote ([requirements](https://github.com/GetStrength-Gym/GetStrengthGym/blob/main/docs/requirements.md))
- ✅ Chose the stack: a Next.js static site on AWS, with our team making content changes instead of a CMS ([ADR-003](https://github.com/GetStrength-Gym/GetStrengthGym/blob/main/docs/context/decisions/ADR-003-maintenance-team-editing.md), [ADR-004](https://github.com/GetStrength-Gym/GetStrengthGym/blob/main/docs/context/decisions/ADR-004-hosting-on-aws.md), [ADR-005](https://github.com/GetStrength-Gym/GetStrengthGym/blob/main/docs/context/decisions/ADR-005-nextjs-static-export.md))
- ✅ Content kept in files, with prices in one place ([ADR-006](https://github.com/GetStrength-Gym/GetStrengthGym/blob/main/docs/context/decisions/ADR-006-content-as-files.md))
- ✅ Designed AWS delivery: private S3 behind CloudFront, with Route 53 at launch ([ADR-007](https://github.com/GetStrength-Gym/GetStrengthGym/blob/main/docs/context/decisions/ADR-007-aws-delivery-route53-oac.md))
- ✅ AWS account set up in the gym's name, and the preview site is live (GS-16)

## 2. Pages

**✅ Done** · October – November 2026 · page layouts; the contact form's sending is in milestone 3

- ✅ Design matched to the gym's MVP, with Home doubling as The Gym page (GS-14, [#7](https://github.com/GetStrength-Gym/GetStrengthGym/pull/7))
- ✅ Home page and shared navigation (GS-15, [#10](https://github.com/GetStrength-Gym/GetStrengthGym/pull/10))
- ✅ About Us and Contact pages (GS-19, [#11](https://github.com/GetStrength-Gym/GetStrengthGym/pull/11))
- ✅ Blog removed at the gym's request; something else will replace it at the same price ([#11](https://github.com/GetStrength-Gym/GetStrengthGym/pull/11))
- ✅ Content and prices are checked at build time, and the live build is blocked until the prices are confirmed (GS-17, [#5](https://github.com/GetStrength-Gym/GetStrengthGym/pull/5))
- ✅ Clean page addresses on AWS, with tests (GS-16, [#9](https://github.com/GetStrength-Gym/GetStrengthGym/pull/9))
- ✅ The preview redeploys itself when a merge to `main` changes the site or the deploy workflow (GS-42, [#13](https://github.com/GetStrength-Gym/GetStrengthGym/pull/13), [ADR-008](https://github.com/GetStrength-Gym/GetStrengthGym/blob/main/docs/context/decisions/ADR-008-auto-deploy-preview.md))

## 3. Content and features

**🏃 Now**

- ⏳ Confirm and add the remaining content with the gym; see the list below (GS-20)
- 🏃 Contact form: agree how messages are sent, then build and test delivery (GS-26)
- ⏳ Publish the privacy policy page once the gym supplies the wording
- ⏳ Decide with the gym what replaces the blog, for example a photo album, at the same price
- ⏭️ Finish the visual design and add the approved photos (GS-23)
- ⏭️ Review the site with the gym and settle the remaining feedback (GS-21)

### Content still to confirm with the gym

| Item | Why it matters |
|---|---|
| Prices, fees, terms and day-pass details, in writing | The live site can't be built until the prices are confirmed |
| A privacy policy for the website | The contact form collects names and emails; the payment provider's policy doesn't cover this site |
| Approved photos, and permission to show the people in them | Interim photos first, professional ones when they're available |
| The gym's story, coaches and services, and the testimonial videos | They replace the placeholders on Home and About Us |
| Phone number and enquiry email address | Shown on Contact once confirmed |
| Member access and staffed or viewing hours | Shown on Home once confirmed |
| A choice of blog replacement | Takes the blog's place at the same price |

## 4. Launch readiness

**⏭️ Next** · DNS planning has started

- 🏃 Plan the DNS rebuild and an email-safe move, with a full record inventory and a reviewed rollback plan (GS-27, GS-35)
- ⏭️ Check mobile layout, accessibility and search basics (GS-24)
- ⏭️ Check links, running costs and the launch checklist (GS-28)
- ⏭️ Final feedback round, and check every page works (GS-31)
- ⏭️ Confirm the production deploy steps in the [developer runbook](https://github.com/GetStrength-Gym/GetStrengthGym/blob/main/docs/maintenance/content-changes.md#live-site-manual)
- ⏭️ Confirm support responsibilities with the gym, including who receives the uptime alerts (GS-22)
- ⏭️ The gym approves the site for launch (GS-34)

## 5. Launch

**⏭️ Next** · date to be agreed with the gym

- ⏭️ Production build with the confirmed prices, uploaded to the live site
- ⏭️ Move getstrength.com to Route 53, then check both the website and the gym's email (GS-33, GS-36)
- ⏭️ Turn on uptime monitoring, so we hear about an outage before the gym does (GS-33)

## 6. Handover and support

**💤 Later** · after launch

- 💤 Finish and deliver the change-request guide and the developer handover, both already drafted (GS-32)
- 💤 Take one real change request all the way from email to live site (GS-37)
- 💤 The gym's final sign-off, and project close-out (GS-29, GS-30)
- 💤 A year of monitoring after launch, fixing free anything we built that breaks ([requirements](https://github.com/GetStrength-Gym/GetStrengthGym/blob/main/docs/requirements.md#after-the-site-is-live))

## Ideas for later

Not scheduled, and not promised. New features get their own quote first.

- 💤 Automatic deploys for the live site, with an approval step. This needs its own ADR first (see [ADR-008](https://github.com/GetStrength-Gym/GetStrengthGym/blob/main/docs/context/decisions/ADR-008-auto-deploy-preview.md#out-of-scope-production)).
- 💤 Animations and other polish, raised at the 2026-10-18 meeting

## Keeping this page current

- The project lead reviews this page at each fortnightly check-in with the gym, and whenever
  scope or status changes. Update the diagram and the **Last updated** date together.
- Mark something ✅ only with evidence: a merged PR, a recorded decision, or a completed check.
  Link the evidence.
- Detailed tasks live on the team's Jira board. Ticket keys such as GS-26 are for the team;
  the board itself is private.
- **This wiki is public.** Never add AWS account or resource IDs, bucket names, preview
  addresses, keys, contact details or private document links.
