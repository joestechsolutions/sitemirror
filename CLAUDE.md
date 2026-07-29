# SiteMirror — Agent Configuration

**Product:** Photo documentation & project tracking for field crews
**Repo:** joestechsolutions/sitemirror
**Local:** ~/sitemirror/
**Stack:** React Native / Expo, Supabase, TypeScript

## Identity

This is a JTS product — a CompanyCam alternative for contractors, cleaners, inspectors, and field crews. Capture, annotate, organize, share job site photos with GPS + timestamps.

## V1 scope (LOCKED — no scope creep)

8 features: auth, projects, photo capture (GPS+timestamp), gallery/timeline, annotations (draw/arrow/circle/text), tags, comments (@mention), shareable links.

Non-goals: invoicing, CRM, estimating, LiDAR, AI analysis, integrations, desktop web.

## Brand posture

Same anti-AI-slop rules as Skate Workshop and Archive. Premium = restraint, type quality, real photography, motion that respects content.

No Material Design defaults. No Tailwind UI Kit cards. No emoji in system copy. No "Let's go!" energy.

## Build discipline

- Ship V1, iterate from real user feedback
- No new features until V1 is used for 7+ days
- One weekend = one iteration
- TestFlight daily cycle

## Architecture

- Expo Router, Supabase (Postgres + Storage + RLS)
- Org-scoped multi-tenant (each company is a tenant)
- Mobile-first, mobile-only for V1
- Skia for annotation drawing layer
- FlashList for gallery performance