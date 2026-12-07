# catarinaux.com

Portfolio of Catarina Santos, UX researcher and designer. Plain HTML and CSS, hosted free on GitHub Pages.

## Structure

| URL | File |
|---|---|
| `/` | `index.html` |
| `/resumecv/` | `resumecv/index.html` |
| `/awards/` | `awards/index.html` |
| `/nhs-redesign/` | `nhs-redesign/index.html` |

Styles live in `assets/css/style.css` (colours and fonts are CSS variables at the top). Images are in `assets/img/`, the resume PDF in `assets/files/`.

## Editing

Edit any `.html` file on github.com (pencil icon) and commit. The site updates in about a minute.

To add a project, copy an `<article class="card">` block in `index.html`.

## Images from Wix

`scripts/wix-assets.txt` lists every image from the old Wix site. The **Import Wix assets** GitHub Action downloads any that are missing into `assets/` and commits them. Run it once (Actions tab → Import Wix assets → Run workflow) **before** cancelling Wix.

## Custom domain

Set the custom domain in Settings → Pages (this adds a `CNAME` file). DNS records needed at the domain registrar:

| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | catarinafs.github.io |
