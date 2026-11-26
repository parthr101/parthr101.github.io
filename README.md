# parthr164.github.io

Parth Rao's personal site — resume/portfolio plus a technical blog — built with
[Hugo](https://gohugo.io) using the
[hugo-resume](https://github.com/eddiewebb/hugo-resume) theme (a Hugo port of
Start Bootstrap's "Resume" template).

## Requirements

- [Hugo](https://gohugo.io/installation/) v0.62 or newer (the standard binary
  is fine — this theme doesn't need the "extended" version).
- Git (the theme is pulled in as a submodule, not vendored).

## Running locally

```bash
git clone --recurse-submodules https://github.com/parthr164/parthr164.github.io.git
cd parthr164.github.io
hugo server -D
```

Then open http://localhost:1313/.

If you ever clone without `--recurse-submodules`, initialize the theme
submodule separately:

```bash
git submodule update --init --recursive
```

## Project structure

- `config.toml` - site config: name, contact handles, section order, theme params.
- `content/_index.md` - homepage summary/bio text.
- `content/projects/creations/` - portfolio/project entries. Each file needs JSON front matter (`title`, `date`, `featured`, `description`, `tags`, `weight`) followed by a Markdown body. Only entries with `"featured": true` show up on the homepage.
- `content/blog/` - blog posts (must live under `blog/`, not `posts/`). Same `featured: true` rule applies for homepage visibility.
- `data/experience.json`, `data/education.json`, `data/skills.json` - the Experience, Education, and Skills sections, rendered from these data files rather than content pages.
- `static/img/avatar.png` - profile photo. Currently a placeholder initials graphic - swap in a real headshot whenever you'd like.
- `i18n/en.json` - label overrides (e.g. renames the "Creations" nav item to "Projects").
- `layouts/partials/portfolio/skills.html` - site-level override of the theme's skills partial. Renders each skill group the same way Experience/Education render each entry (heading + plain text line), with no icons. Edit this file, not the one inside `themes/hugo-resume/` - the theme's copy is ignored as long as this one exists.
- `layouts/partials/about.html` - site-level override of the theme's about partial. Only change from the theme's original: the GitHub/LinkedIn social icons open in a new tab (`target="_blank" rel="me noopener"`). Edit this file, not the one inside `themes/hugo-resume/` - same override mechanism as the skills partial above.

## Adding a blog post

```bash
hugo new blog/my-post-title.md
```

Edit the generated front matter and set `featured: true` if you want it to
appear on the homepage as well as its own page.

## Adding a project

Add a new file under `content/projects/creations/`, following the JSON
front-matter format used in `ai-quiz-generation.md`.

## Deploying to GitHub Pages

This repo includes a GitHub Actions workflow
(`.github/workflows/hugo.yaml`) that builds the site with Hugo and deploys it
to GitHub Pages on every push to `main`.

One-time setup after pushing to `https://github.com/parthr164/parthr164.github.io`:

1. In the repo, go to **Settings → Pages**.
2. Under **Build and deployment → Source**, select **GitHub Actions**.
3. Push to `main` (or re-run the workflow from the **Actions** tab).

The site will then be live at **https://parthr164.github.io/**.

```bash
git remote add origin https://github.com/parthr164/parthr164.github.io.git
git branch -M main
git push -u origin main
```

## Known gaps

- No author photo yet — `static/img/avatar.png` is a generated placeholder.
- No phone number included on the site (intentional).