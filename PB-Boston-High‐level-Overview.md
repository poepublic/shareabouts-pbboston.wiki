# Shareabouts PB Boston — Cycle 3 Analysis

## What This Repo Is

This is a **Shareabouts** instance (a crowdsourced mapping platform by OpenPlans) customized for **Boston's Participatory Budgeting** program ("Ideas in Action"). Residents drop pins on a map to propose ideas for how to spend $2M of the city's budget. It's a Django + Backbone.js app deployed on **Google Cloud Run**.

---

## Architecture Overview

```mermaid
graph TD
    A[Flavor Config<br>src/flavors/cycleN/] --> B[Django App<br>src/project/, src/sa_web/]
    B --> C[Shareabouts API<br>shareaboutsapi.poepublic.com]
    D[Shared Assets<br>src/pbboston/static/] --> B
    E[.env files] --> B
    F[Dockerfile] --> G[Cloud Run]
    B --> G
```

### Key components:

| Component | Path | Purpose |
|-----------|------|---------|
| **Flavor configs** | `src/flavors/cycle{1,2,3}/` | Per-cycle customization (form fields, categories, pages, styles) |
| **Shared PB Boston code** | `src/pbboston/static/` | JS/CSS shared across all cycles |
| **Django web app** | `src/sa_web/`, `src/project/` | Core Shareabouts client-side app |
| **Environment configs** | `.env.cycle{N}.{staging,prod}` | API keys, dataset URLs, feature flags |
| **Translations** | `src/conf/locale/{lang}/` | 8 languages (en, es, ht, zh-hans, ar, pt-br, so, vi) |
| **Dockerfile** | `Dockerfile` | Two-stage build (Node for assets → Python for app) |

---

## The Flavor System — How Cycles Work

Each PB cycle is a **"flavor"** — a self-contained directory under `src/flavors/` that overrides/extends the base Shareabouts app. The active flavor is set via:

1. **`SHAREABOUTS_FLAVOR` env var** (e.g., `cycle3`) — used at runtime
2. **`ARG SHAREABOUTS_FLAVOR` in Dockerfile** (line 39) — used at build time for `collectstatic`

### Flavor directory structure:

```
src/flavors/cycle3/
├── config.yml                    # ← THE main config file (1085 lines)
├── _config.translations.py       # Auto-generated translation strings
├── templates/
│   ├── index.html                # Main page template (extends base.html)
│   ├── new_place_email_body.html # Email notification template
│   └── prelaunch.html            # Pre-launch holding page
├── jstemplates/
│   ├── pages/
│   │   ├── overview.html         # "About" landing page content
│   │   ├── features.html
│   │   └── why.html
│   ├── important-updates.html    # Banner messages
│   ├── place-form.html           # Idea submission form template
│   ├── place-detail.html         # Idea detail view
│   └── ... (more form/display templates)
├── static/
│   ├── css/custom.css            # Cycle-specific styles (42KB!)
│   ├── js/                       # 12 extension scripts
│   ├── img/                      # Category icons, logos, etc.
│   └── data/                     # GeoJSON for neighborhoods
└── scripts/
    └── simplify_neighborhoods.py
```

---

## What's in Cycle 3 Today

> [!IMPORTANT]
> Cycle 3 was created by copying cycle 2 assets (commit `9f0600ad`: *"Copy assets from Cycle 2 for Cycle 3"*). It is **essentially a clone of cycle 2** and has not been updated with cycle-3-specific content yet.

### Evidence of this:

- The [overview.html](file:///home/mjumbewu/Code/PoePublic/shareabouts-pbboston/src/flavors/cycle3/jstemplates/pages/overview.html) still says *"Cycle Two of Ideas in Action starts this summer!"* and references July 2025 dates
- The post-close text references *"Voting will take place in January of 2026"*
- Partner organizations list is from cycle 2
- The "Past PB Cycles" nav only links to Cycle 1 (needs to add Cycle 2)
- No `.env.cycle3.*` files exist yet

---

## Key Files You'll Need to Update for Cycle 3

### 1. Config — [config.yml](file:///home/mjumbewu/Code/PoePublic/shareabouts-pbboston/src/flavors/cycle3/config.yml)

This is the heart of each cycle. Key sections to review:

| Section | Lines | What to update |
|---------|-------|----------------|
| **`place.title`** | ~479 | Budget amount if changed (currently "$2 million") |
| **`place.adding_supported`** | ~467-469 | Idea submission date window |
| **`place_types`** | ~77-457 | Categories (may change per cycle) |
| **Partner orgs list** | ~598-695 | `submission_event_partner` options — **will almost certainly change** |
| **Neighborhoods** | ~746-878 | Likely stable, but verify |
| **Demographic fields** | ~888-963 | Likely stable |
| **Pages / nav** | ~1002-1054 | Add Cycle 2 link to "Past PB Cycles" |

### 2. Overview page — [overview.html](file:///home/mjumbewu/Code/PoePublic/shareabouts-pbboston/src/flavors/cycle3/jstemplates/pages/overview.html)

- Update cycle name ("Cycle Three" vs "Cycle Two")
- Update dates for idea submission period
- Update dates for review period, workshops, voting
- Update budget amount if different

### 3. Important updates banner — [important-updates.html](file:///home/mjumbewu/Code/PoePublic/shareabouts-pbboston/src/flavors/cycle3/jstemplates/important-updates.html)

Currently commented out. You may want to enable this with cycle 3 messaging.

### 4. Past Cycles navigation — [config.yml lines 1008-1013](file:///home/mjumbewu/Code/PoePublic/shareabouts-pbboston/src/flavors/cycle3/config.yml#L1008-L1013)

Currently only links to Cycle 1. **Add a link to Cycle 2:**
```yaml
  - title: _(Past PB Cycles)
    slug: past-cycles
    pages:
      - title: _(Cycle 1 (2024))
        url: /cycle1/
        external: true
      - title: _(Cycle 2 (2025))   # ← ADD THIS
        url: /cycle2/
        external: true
```

### 5. Environment files — **NEW FILES NEEDED**

Create `.env.cycle3.staging` and `.env.cycle3.prod` based on the cycle 2 versions. Key vars:

| Variable | What to set |
|----------|-------------|
| `SHAREABOUTS_FLAVOR` | `cycle3` |
| `SHAREABOUTS_DATASET_ROOT` | New API dataset URL (e.g., `.../datasets/cycle3`) |
| `SHAREABOUTS_DATASET_KEY` | New API key for the cycle 3 dataset |
| `SHAREABOUTS__APP__GO_LIVE_DATE` | When cycle 3 goes live |
| `SHAREABOUTS__PLACE__ADDING_SUPPORTED__UNTIL` | Submission deadline |
| `SITE_ROOT` | `https://participate.boston.gov/` (prod) |

### 6. Dockerfile — [line 39](file:///home/mjumbewu/Code/PoePublic/shareabouts-pbboston/Dockerfile#L39)

Update the default build arg:
```dockerfile
ARG SHAREABOUTS_FLAVOR=cycle3
```

### 7. Translations — [_config.translations.py](file:///home/mjumbewu/Code/PoePublic/shareabouts-pbboston/src/flavors/cycle3/_config.translations.py)

This file is **auto-generated** by the `flavormessages` management command. After updating `config.yml` and templates, run:
```bash
python src/manage.py flavormessages
```
Then update the `.po` files in `src/conf/locale/` for each language and compile:
```bash
python src/manage.py compilemessages
```

---

## Deployment Pipeline

```mermaid
flowchart LR
    A[Edit flavor files] --> B[Update .env files]
    B --> C["Update Dockerfile<br>ARG SHAREABOUTS_FLAVOR=cycle3"]
    C --> D["gcloud builds submit<br>(or Cloud Build trigger)"]
    D --> E["Set env vars on Cloud Run<br>gcloud run services update ..."]
```

The project uses **Cloud Build** (see [cloudbuild.yaml](file:///home/mjumbewu/Code/PoePublic/shareabouts-pbboston/cloudbuild.yaml)) with continuous deployment triggers. Per [GCP-SETUP.md](file:///home/mjumbewu/Code/PoePublic/shareabouts-pbboston/GCP-SETUP.md):

```bash
# Set env vars on the service
gcloud run services update shareabouts-pbboston-staging \
  --env-vars-file=<(cat .env.cycle3.staging | python3 env2yml.py)
```

---

## Git Branch Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Current development (cycle 3 prep) |
| `cycle1` | Frozen cycle 1 code |
| `cycle2` | Frozen cycle 2 code |
| `cycle2-closed` | Post-close cycle 2 state |
| `prod` | Production deployment |

---

## Checklist: Preparing Cycle 3

- [ ] Update [overview.html](file:///home/mjumbewu/Code/PoePublic/shareabouts-pbboston/src/flavors/cycle3/jstemplates/pages/overview.html) with cycle 3 dates, messaging
- [ ] Update [config.yml](file:///home/mjumbewu/Code/PoePublic/shareabouts-pbboston/src/flavors/cycle3/config.yml) partner organizations list
- [ ] Update config.yml submission date window (`place.adding_supported`)
- [ ] Add Cycle 2 to "Past PB Cycles" nav in config.yml
- [ ] Review/update categories in `place_types` if needed
- [ ] Review/update budget amount ($2M) if changed
- [ ] Create `.env.cycle3.staging` and `.env.cycle3.prod`
- [ ] Create cycle 3 dataset on the Shareabouts API
- [ ] Update `Dockerfile` build arg to `cycle3`
- [ ] Regenerate translations: `python src/manage.py flavormessages`
- [ ] Send updated `.po` files for translation (8 languages)
- [ ] Compile translations: `python src/manage.py compilemessages`
- [ ] Update [important-updates.html](file:///home/mjumbewu/Code/PoePublic/shareabouts-pbboston/src/flavors/cycle3/jstemplates/important-updates.html) if needed
- [ ] Test locally with `SHAREABOUTS_FLAVOR=cycle3`
- [ ] Deploy to staging and verify
- [ ] Deploy to production
