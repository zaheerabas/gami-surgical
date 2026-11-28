# Gami Surgical WordPress theme

[![Live](https://img.shields.io/badge/Live-gamisurgical.com-1F6FEB?style=flat-square&logo=googlechrome&logoColor=white)](https://gamisurgical.com) ![Type](https://img.shields.io/badge/Client%20project-555?style=flat-square) [![Built by](https://img.shields.io/badge/Built%20by-Zaheer%20Abbas-0A66C2?style=flat-square&logo=github&logoColor=white)](https://github.com/zaheerabas) [![Latest release](https://img.shields.io/github/v/release/zaheerabas/gami-surgical?style=flat-square)](https://github.com/zaheerabas/gami-surgical/releases/latest)

Custom WordPress theme for [Gami Surgical](https://gamisurgical.com), a manufacturer of surgical, dental and beauty instruments shipped worldwide. Client project, developed by [Zaheer Abbas](https://github.com/zaheerabas).

## Features

- **WooCommerce catalogue**: online orders, quote requests, or both.
- **Product specification fields** and instrument categories with dedicated archive and single templates.
- **Elementor Theme Builder** locations and widgets.
- **Yoast SEO** breadcrumbs and schema.
- **Built-in blog / article system.**
- **One-click updates** from GitHub Releases (see below).

## Install

1. Download `gami-surgical.zip` from the [latest release](https://github.com/zaheerabas/gami-surgical/releases/latest).
2. WordPress → Appearance → Themes → **Add New** → **Upload Theme**, then activate.
3. Requires WordPress 6.2+ and PHP 7.4+.


## One-click updates from GitHub Releases

Every site running this theme checks the latest release of
`zaheerabas/gami-surgical` (every 12 hours) and shows the normal
**Update now** button in Appearance → Themes when the release is newer
than the installed version. The repo must be **public**.

### Shipping a new version

1. Change the theme files.
2. Raise `Version:` in `style.css` (e.g. `1.14.0` → `1.15.0`).
3. Commit and push to `main`. The *Release theme* action sees the new
   version, builds `gami-surgical.zip` and publishes release `v1.15.0`.
   (Pushes that don't change the version publish nothing.)

   Or by hand: GitHub → Releases → *Draft a new release* → tag `v1.15.0`,
   attach your zip (name it `gami-surgical.zip`, with a `gami-surgical/`
   folder inside containing `style.css`), write the changelog, *Publish*.

The release number must be higher than the installed `Version:`, and must match
the `Version:` inside the zip, otherwise WordPress keeps offering the update.

To see an update right away: Dashboard → Updates → **Check again**.

The repo is set by `GAMI_GITHUB_REPO` in `inc/github-updater.php`.

## Blog and articles

- When the theme is installed or updated it sets up the **Blog** page
  (reuses an existing page with the slug `blog`, otherwise creates one).
- Blog page sections and article extras can be switched on and off in
  **Appearance → Customize → Gami Surgical → Blog and articles**.
- Articles live in `articles/`, one folder per article: `article.html` (the
  text only), a 1600 x 900 featured image and `seo.txt` (post title, slug,
  category, tags, excerpt, Yoast fields, image alt text). See
  `articles/README.txt` for publishing steps. Each release carries them as
  `gami-surgical-articles.zip`.

---

**Live:** [gamisurgical.com](https://gamisurgical.com) · Developed by [Zaheer Abbas](https://github.com/zaheerabas) for Gami Surgical · [LinkedIn](https://www.linkedin.com/in/iamzaheerabbas)
