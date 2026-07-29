# SiteMirror

Photo documentation & project tracking for field crews. Capture, annotate, organize, and share job site photos with GPS + timestamps, project timelines, tags, and team communication.

A JTS build — React Native / Expo, Supabase backend, iOS + Android from one codebase.

## What it does

Contractors, cleaners, inspectors, and field crews take photos on job sites. Those photos need to be organized by project, tagged, annotated, and shared with the team and clients — with proof of when and where they were taken.

**Core loop:**
1. Open app → pick or create a project
2. Take photos (auto-tagged with GPS + timestamp)
3. Annotate (draw, arrow, circle, text, measurements)
4. Photos auto-organize into project timeline
5. Share gallery link with client or team
6. Comment + @mention on photos

## V1 scope (ship this, nothing else)

### Must-haves
1. **Auth** — email/password + magic link, org-based (each company is a tenant)
2. **Projects** — create, list, archive. Each project has a name, address, client, status
3. **Photo capture** — in-app camera, auto GPS + timestamp metadata, assign to project
4. **Photo gallery** — grid view per project, chronological timeline, filter by tag
5. **Annotations** — draw (freehand, arrow, circle, text), measurements, color picker
6. **Tags** — create and apply tags to photos, filter across projects
7. **Comments** — leave comments on photos, @mention team members
8. **Share** — generate a shareable link for a project gallery (no login required for viewer)

### Explicit non-goals (v1)
- ❌ No invoicing / payments
- ❌ No CRM / lead management
- ❌ No estimating / proposals
- ❌ No LiDAR measurements (v2)
- ❌ No AI photo analysis (v2)
- ❌ No integrations with JobNimbus / AccuLynx / etc.
- ❌ No desktop web app (mobile-first, mobile-only v1)

## Tech stack

- **Frontend:** React Native / Expo, TypeScript, Expo Router
- **Backend:** Supabase (Postgres, Storage, RLS, Auth)
- **Maps:** react-native-maps for project geolocation
- **Camera:** expo-camera, expo-image-picker
- **Annotations:** Skia (drawing layer over photos)
- **Gallery:** FlashList for performance
- **Sharing:** Supabase Storage signed URLs

## Architecture

```
mobile (Expo RN)  ←→  Supabase
  ├── Auth (magic link + email)
  ├── Postgres (projects, photos, tags, comments, orgs)
  ├── Storage (photo files, annotation layers)
  └── RLS (org-scoped — users only see their org's data)
```

### Schema sketch (v1)

```sql
orgs (id, name, plan, created_at)
org_members (org_id, user_id, role: admin|member)
projects (id, org_id, name, address, lat, lng, client_name, status, created_at)
photos (id, project_id, uploaded_by, storage_path, annotation_path, lat, lng, taken_at, created_at)
tags (id, org_id, name, color)
photo_tags (photo_id, tag_id)
comments (id, photo_id, user_id, text, created_at, mentions: jsonb)
shared_links (id, project_id, token, expires_at, created_at)
```

## Getting started

```bash
npm install
npx expo start
```

## License

Proprietary — Joe's Tech Solutions LLC