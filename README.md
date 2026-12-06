# dimitriosmelissourgos.com

Personal academic website of Dimitrios Melissourgos, built with [Hugo](https://gohugo.io/) and hosted on GitHub Pages.

**Live site:** https://dimitriosmelissourgos.com

## Contents

- [Turning the Personnel Package on and off](#turning-the-personnel-package-on-and-off)
- [Editing the site](#editing-the-site)
- [How publishing works](#how-publishing-works)
- [Domain and DNS](#domain-and-dns)
- [Repository layout](#repository-layout)
- [Troubleshooting](#troubleshooting)

---

## Turning the Personnel Package on and off

The **Personnel Package** menu item is controlled by one switch. When it is off, these are left out of the website entirely, not just unlinked:

- the menu item
- the page at `/personnel-package/`
- every document and figure inside `content/personnel-package/`
- the "← Personnel Package" link at the bottom of the CV page

Anyone who goes to those addresses gets "page not found".

### The button (recommended)

1. Open the repository on GitHub and click the **Actions** tab.
2. In the left sidebar, click **Personnel Package visibility**.
3. Click **Run workflow**, on the right.
4. Choose **Show** or **Hide**, then click the green **Run workflow** button.

The site updates about a minute later. The GitHub mobile app has the same Actions tab, so this works from a phone too.

The button changes one line in `content/personnel-package/index.md`, saves the change to the repository, and rebuilds the site. Pressing it with the setting that's already active is harmless: it changes nothing and just rebuilds the site.

> **After using the button, run `git pull` before editing the site on your computer.** The button saves its change on GitHub, so your local copy is one commit behind until you pull. If you forget, your next push is rejected. Run `git pull`, then push again.

### By hand

The switch is the `draft:` line near the top of `content/personnel-package/index.md`:

```yaml
draft: true    # hidden
draft: false   # visible
```

Change it, commit, and push. You can also do this on GitHub: open the file, click the pencil icon, edit the line, and click **Commit changes**. The site rebuilds automatically.

### Hidden does not mean private

This repository is **public**. While the package is hidden it isn't on the website, but anyone can still open its files on GitHub, under `content/personnel-package/` and in the commit history.

To keep the files private while the site stays public, make the repository private: **Settings → General → Danger Zone → Change visibility**. GitHub Pages only serves sites from private repositories on a paid plan, such as GitHub Pro. On the free plan, making the repository private takes the website offline.

### Adding files to the Personnel Package

Put any file that belongs only to the Personnel Package inside `content/personnel-package/`, so the switch hides it too. Link to it with the `/personnel-package/` prefix:

```markdown
[Fall 2026 syllabus](/personnel-package/docs/syllabi/cis337_fall2026.pdf)
![Ratings over time](/personnel-package/images/evaluations/fig1_overall_ratings_over_time.png)
```

Files in `static/` are always published, whatever the switch says. Don't put Personnel Package material there.

---

## Editing the site

| What | Where |
|---|---|
| Name, bio, research interests, social links | `hugo.yaml`, under `params` |
| Menu items | `hugo.yaml`, under `menu.main`; the Personnel Package entry is in `content/personnel-package/index.md` |
| Home page text | `content/_index.md` |
| CV | `content/cv.md` |
| Publications (one file each) | `content/publications/` |
| Personnel Package | `content/personnel-package/index.md`, plus its `docs/` and `images/` folders |
| Profile photo and other always-public files | `static/` |
| Page layout and styling | `themes/academic/` |

### Previewing on your computer

Install **Hugo extended, version 0.153.1**, the version the live site is built with ([releases](https://github.com/gohugoio/hugo/releases/tag/v0.153.1)). Then run this from the repository folder:

```sh
hugo server       # preview the site as it would publish
hugo server -D    # also show the Personnel Package, even while it's hidden
```

Open http://localhost:1313. The preview refreshes as you save files.

---

## How publishing works

Every push to `main` rebuilds and publishes the site through GitHub Actions (`.github/workflows/deploy.yml`). Builds take about a minute; progress shows in the **Actions** tab.

| Workflow | Runs when | What it does |
|---|---|---|
| `deploy.yml`, "Deploy Hugo site to GitHub Pages" | On every push to `main`, or manually | Builds the site with Hugo and publishes it |
| `personnel-package.yml`, "Personnel Package visibility" | Manually (the button) | Flips the `draft:` switch, commits it, and runs the deploy |

To rebuild without changing anything: **Actions → Deploy Hugo site to GitHub Pages → Run workflow**.

> Changing anything in `.github/workflows/` from the command line requires the GitHub CLI to have the `workflow` permission. If a push is rejected with *"refusing to allow an OAuth App to create or update workflow"*, run `gh auth refresh -h github.com -s workflow` and push again.

---

## Domain and DNS

The site moved from `dimitrismel.github.io` to `dimitriosmelissourgos.com` on 2026-12-06.

- **Registrar and DNS:** Cloudflare
- **Hosting:** GitHub Pages, from this repository

### Cloudflare DNS records

All records are set to **DNS only** (grey cloud), not Proxied. GitHub has to reach the site directly to issue and renew its HTTPS certificate.

| Type | Name | Content |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |
| CNAME | `www` | `dimitrismel.github.io` |

### GitHub Pages settings

In this repository: **Settings → Pages**

- **Source:** GitHub Actions
- **Custom domain:** `dimitriosmelissourgos.com`
- **Enforce HTTPS:** on

GitHub issues and renews the HTTPS certificate automatically. The repository has no `CNAME` file because sites published through GitHub Actions don't use one; the domain is set only in the Pages settings.

### Redirects

These all redirect to https://dimitriosmelissourgos.com:

- `http://dimitriosmelissourgos.com`
- `www.dimitriosmelissourgos.com`
- `https://dimitrismel.github.io/...` (old links keep working)

### Optional: verify the domain with GitHub

Verifying the domain stops anyone else from using it for their own GitHub Pages site.

1. Go to your GitHub profile **Settings → Pages → Add a domain**.
2. Add the TXT record GitHub shows you in Cloudflare.
3. Click **Verify**.

### Domain renewal

The domain is registered at Cloudflare. Keep auto-renew on and the payment method current. If the domain lapses, the site goes offline.

---

## Repository layout

```
.github/workflows/
  deploy.yml              build + publish on every push to main
  personnel-package.yml   the Show/Hide button
content/
  _index.md               home page
  cv.md                   CV
  publications/           one file per publication
  projects/
  personnel-package/      page bundle: everything here is hidden with the switch
    index.md              the page (contains the draft: switch)
    docs/                 syllabi, graded work, exercises, labs, evaluations, ...
    images/evaluations/   figures used on the page
static/                   always-published files (profile photo, ...)
themes/academic/          layout templates and CSS
hugo.yaml                 site settings, menu, profile info
```

`public/` and `resources/` are build output, so git ignores them and they don't need to be committed.

---

## Troubleshooting

**The site didn't update after a push.** Check the **Actions** tab. A red ✗ on the latest "Deploy Hugo site to GitHub Pages" run means the build failed; click it to see why. A failed build leaves the previous version online.

**`git push` is rejected with "Updates were rejected because the remote contains work..."** The button probably made a commit on GitHub. Run `git pull`, then push again.

**The button finished but the site didn't change.** Open the "Personnel Package visibility" run. If it says *"Already set to …"*, the package was already in that state. Otherwise, check that a "Deploy Hugo site to GitHub Pages" run started right after it and succeeded.

**The domain shows a certificate warning or doesn't load.** Check that the Cloudflare records above are still there and still set to **DNS only**, and that **Settings → Pages** shows the custom domain with "DNS check successful".
