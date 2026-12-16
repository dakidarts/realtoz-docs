# RealToz

**Property with perspective.** A complete, dynamically branded real-estate platform built with Django 5.2 — public website, client account centre, staff console, Content Studio, Email Studio, Banner Studio, media library, commerce, services, newsletter, support, analytics and licensing.

![Django 5.2](assets/badges/django.svg) ![Python 3.12+](assets/badges/python.svg) ![Tests 444 passing](assets/badges/tests.svg) ![Locales 6 · RTL](assets/badges/locales.svg) ![Version 1.0.0](assets/badges/version.svg) ![Editions Dakidarts® · Codester](assets/badges/edition.svg) ![Maps Google · OpenStreetMap](assets/badges/maps.svg) ![Responsive Desktop · Mobile](assets/badges/responsive.svg)

## Overview

RealToz is built from the RealToz design system and is fully database-driven. Buyers can rebrand the brand name, domain, contact details, socials, logo, favicon, fonts, colours, copy, SEO and providers from **Space → Settings** without editing Python, templates or CSS.

- **Dynamic branding and theme tokens** for the public site and console, with light/dark themes and six manually written locales including Arabic RTL.
- **Content Studio** with live preview at 1440 / 820 / 390, structure rail, inspector, WYSIWYG fields, media picker, revisions, reusable sections, section library previews and theme/SEO/page settings.
- **Email Studio** rebuilt as a CMS-style block editor with WYSIWYG blocks, more campaign templates and editable transactional/platform emails honoured at runtime.
- **Banner Studio** with 12 templates including popup variants, WYSIWYG body copy, scheduling, targeting, impressions and click telemetry.
- **Media library and shared image lightbox** with a right-side asset drawer showing telemetry, usage across content, variants, activity and real actions, plus a responsive full-image lightbox for public galleries and media previews with zoom, pan, keyboard and touch controls.
- **Public newsletters and banners**: the home feature banner overlays the hero, and newsletter signup surfaces (footer band, newsletter panel and article sidebar) share a polished, responsive, flat design with working inline forms and no duplicate footer signup.
- **Maps** using Google Maps Embed API when `GOOGLE_MAPS_EMBED_KEY` is configured and OpenStreetMap embed/fallback otherwise.
- **Account centre** with a left-panel navigation for profile, saved homes, saved searches, wishlist, orders, viewings, service briefs, support tickets, notifications, connections and security.
- **Structured console editors** replacing raw JSON textareas for translations, lists, galleries, social links, specs and segment rules.
- **Commerce, payments and operations**: Stripe/PayPal/Flutterwave, webhooks/refunds, service delivery workspace, support inbox, first-party analytics, notifications, audit trail and S3/CloudFront storage.
- **Licensing**: Dakidarts® signed locked edition with mandatory LicenseHub enforcement and domain lock; Codester edition without the LicenseHub client.

## Screenshot gallery

### Public website

| Screenshot | What it shows |
| --- | --- |
| [![Public home](assets/screenshots/home.png)](assets/screenshots/home.png) **Public home** | Announcement top bar, navigation, home hero with the feature banner overlaid on the hero and property discovery. |
| [![Mega menu](assets/screenshots/mega-menu.png)](assets/screenshots/mega-menu.png) **Mega menu** | Explore mega menu with image cards for every menu item and a featured panel. |
| [![Property search](assets/screenshots/properties.png)](assets/screenshots/properties.png) **Property search** | Search icon wired inside the keyword filter, with type, location and budget filters. |
| [![Property detail](assets/screenshots/property-detail.png)](assets/screenshots/property-detail.png) **Property detail** | Detail header with price, badges, gallery and the enquiry sidebar. |
| [![Image lightbox](assets/screenshots/lightbox.png)](assets/screenshots/lightbox.png) **Image lightbox** | Full image preview with zoom, previous/next, thumbnails, download and open-original controls on desktop and mobile. |
| [![Location map](assets/screenshots/property-map.png)](assets/screenshots/property-map.png) **Location map** | OpenStreetMap fallback when Google Maps isn't configured; Google Maps Embed API is used when configured. |
| [![Footer & newsletter](assets/screenshots/footer-newsletter.png)](assets/screenshots/footer-newsletter.png) **Footer & newsletter** | Integrated footer newsletter band with inline signup, privacy note and footer links. |
| [![Newsletter signup](assets/screenshots/newsletter-panel.png)](assets/screenshots/newsletter-panel.png) **Newsletter signup** | Rich public newsletter panel with a labelled email field, subscribe button and privacy note. |

### Content, email, banners and media

| Screenshot | What it shows |
| --- | --- |
| [![Content Studio](assets/screenshots/content-studio.png)](assets/screenshots/content-studio.png) **Content Studio** | Full-screen visual page editor with structure rail, live preview, inspector and section library. |
| [![Email Studio](assets/screenshots/email-studio.png)](assets/screenshots/email-studio.png) **Email Studio** | Block email editor with live preview, inspector, templates and transactional overrides. |
| [![Banner Studio](assets/screenshots/banner-studio.png)](assets/screenshots/banner-studio.png) **Banner Studio** | WYSIWYG banner builder with popup preview, templates, layers and targeting. |
| [![Media library](assets/screenshots/media-library.png)](assets/screenshots/media-library.png) **Media library** | Asset library with a right-side drawer for telemetry, usage, metadata and actions. |
| [![Section library](assets/screenshots/section-library.png)](assets/screenshots/section-library.png) **Section library** | Live preview cards for every reusable section type. |

### Account centre and staff console

| Screenshot | What it shows |
| --- | --- |
| [![Account centre](assets/screenshots/account-centre.png)](assets/screenshots/account-centre.png) **Account centre** | Customer account with a left navigation panel, saved items, orders, briefs and preferences. |
| [![Staff overview](assets/screenshots/dashboard.png)](assets/screenshots/dashboard.png) **Staff overview** | Console overview with setup checklist, analytics, quick actions and recent activity. |

## Quick start

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# edit DJANGO_SECRET_KEY, SITE_URL, hosts and optional providers
python manage.py migrate
python manage.py seed_realtoz --demo
python manage.py collectstatic --noinput
python manage.py runserver 8066
```

Open `http://127.0.0.1:8066/` for the public site, `/account/` for the client account centre and `/space/` for the staff console. The seeded owner is `owner@realtoz.com`; the demo password is printed by the seed command.

## Project structure

```text
config/                 settings, URLs, edition marker and signature verification
apps/
  core/                 site/theme settings, maps, icons, widgets, audit, health
  accounts/             UUID users, roles, OAuth, invitations, account centre
  cms/                  pages, sections, editor, renderer, revisions, sitemap
  properties/           portfolio, locations, viewings, inquiries, saved searches
  projects/             developments, units, facts, enquiries
  services/             catalogue, briefs, proposals, milestones, deliverables
  catalog/              RealToz Living shop, cart, orders, reviews, wishlist
  journal/              articles, categories, comments
  newsletter/           lists, subscribers, segments, Email Studio, campaigns
  banners/              templates, popups, scheduling, telemetry, seeding
  media_library/        assets, folders, variants, usage, drawer telemetry
  payments/             Stripe, PayPal, Flutterwave, webhooks, refunds
  support/              contact inbox, tickets, canned replies, SLA
  dashboard/            /space/ console and workbenches
  licensing/            Dakidarts LicenseHub client (excluded from Codester)
templates/              public, console, emails and section templates
static/                 CSS, dashboard editors and vanilla JS
docs/                   markdown docs and source screenshots
scripts/                documentation, distribution and translation tools
```

## Documentation

The documentation site is generated into `documentations/` by `scripts/build_documentation.py` and published at <https://realtoz.dakidarts.com>. Start with:

- [Overview](overview.html)
- [Installation](installation.html)
- [Configuration](configuration.html)
- [Content Studio](content-studio.html)
- [Email Studio](email-studio.html)
- [Licensing](licensing.html)
- [Distribution](distribution.html)
- [Testing](testing.html)

## Editions, licensing and demo

- **Dakidarts®** — signed, locked marker, mandatory LicenseHub enforcement and domain lock. There is no buyer-facing enforcement switch.
- **Codester** — ships without the LicenseHub client and routes; the Codester marketplace licence applies.
- **Demo** — `REALTOZ_ENV=demo` runs the normal product read-only for preview. The demo is an environment, not a buyer download.

## Verification

```bash
python manage.py check
python manage.py makemigrations --check --dry-run
python manage.py test tests -v 2
python manage.py collectstatic --noinput
python scripts/build_documentation.py
```

---

Generated by `../scripts/build_documentation.py`. This directory is its own Git repository and is published at <https://realtoz.dakidarts.com>. Do not hand-edit the generated HTML; edit the generator and rebuild.
