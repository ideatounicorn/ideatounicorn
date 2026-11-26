# Hi, I'm Chirag 👋

**Senior Product Manager turning into a product builder.**

I've spent my career writing PRDs, sizing markets and prioritising roadmaps. Now I also take those ideas all the way to production myself: I write the spec, make the architecture calls, ship the code, instrument the analytics, and iterate on what users actually do.

Everything below was taken from idea to working product by me, using AI coding tools as my engineering team.

---

## 🎓 Indian School of Skills: an online bootcamp, plus the LMS that runs it

> *India's first selective, live, online school for skill-first careers.*  ·  [indianschoolofskills.org](https://indianschoolofskills.org)

Two products, built and run end-to-end:

**1. Marketing site and admissions funnel**
- Programme pages, brochure downloads, a Free Skill Check, applications and counselling bookings
- Full conversion tracking: GA4, Google Ads, Meta Pixel + server-side Conversions API (de-duplicated by event id), and named PostHog events for every step of the funnel
- Bot protection (Cloudflare Turnstile), rate limiting, and a security build that keeps internal docs from ever being served publicly
- End-to-end tests (Playwright) and SEO audits in the workflow

**2. ISS Learning, the student platform** (`app.indianschoolofskills.org`)
- Google sign-in and email codes, curriculum and progress, live sessions on Google Meet or YouTube Live with automatic attendance, recordings, notifications and a calendar feed
- Fees with instalments that auto-pause access when a payment is missed and restore it when paid
- A staff console for programmes, cohorts, content, sessions, attendance and people
- **Product decision:** designed to run at **$0/month** on Cloudflare's free tier, including an email router that spreads sends across several free providers

`TypeScript` `React` `Cloudflare Workers` `D1` `Hono` `PostHog` `Playwright`

---

## 📱 Consumer apps

### 🚶 StrideClub (StepsMaxxing): social walking challenges
Turns your daily steps into a journey from your home city ("you've walked Delhi → Agra"), with friend leaderboards, streaks, badges and shareable cards. Companies can run team step competitions from an HR dashboard.
- Native **iOS** (SwiftUI, HealthKit, MapKit, widgets) and **Android** (Kotlin, Jetpack Compose, Health Connect) apps on one shared API
- Competitions run themselves: scheduled → live → locked → completed, with auto-balanced teams and capped push notifications
- **Privacy by design:** step times and exact locations are never stored, and HR only ever sees aggregates (teams under 5 people stay hidden). Flagged India's DPDP Act review as a launch gate.

`Swift` `Kotlin` `Cloudflare Workers` `React`

### 🔭 Astrochirag: Hindi-first Vedic astrology
An accurate kundli, a personal daily reading with panchang, kundli matching, and answers to life questions grounded in your own chart.
- Built its own astronomy engine and validated its accuracy against Swiss Ephemeris in CI
- **Product decision:** v1 uses no AI at runtime. Every word comes from computed chart facts and editable phrase banks, so readings are consistent, explainable and cheap to serve. Decisions are recorded as ADRs.

`TypeScript` `Fastify` `Node`

### 🤟 HelloHands: learn sign language (in build)
An iOS app for learning ASL through short looping video lessons.
- Wrote the PRD (lesson player, haptics, paywall, design system), a full 4-stage curriculum of ~840 signs, and competitor teardowns
- Lesson videos generated with AI video tools, with tested prompts and review notes for each run

`Swift` `SwiftUI` `RevenueCat`

---

## 🧭 How I build

| As a PM I… | …and now I also |
|---|---|
| Write PRDs and acceptance criteria | Turn them into automated end-to-end tests |
| Define success metrics | Instrument the events myself (PostHog, GA4, Meta CAPI) |
| Weigh trade-offs with engineering | Record architecture decisions (ADRs) and own the cost |
| Plan launches | Deploy to production and watch what happens |

**Toolkit:** TypeScript · React · Swift / SwiftUI · Kotlin · Python · Cloudflare (Workers, D1, Pages) · Supabase · PostHog · Playwright · Claude Code and other AI coding tools

---

<sub>Most of my code lives in private repos because these are live products. Happy to walk you through any of them on a call.</sub>
