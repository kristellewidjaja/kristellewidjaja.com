# kristellewidjaja.com

My personal website, live at [kristellewidjaja.com](https://kristellewidjaja.com).

## How it works

`build.py` turns the files in `content/` into a static site in `site/`. It uses only the Python standard library, so there is nothing to install.

```
content/
  profile.json      name, links, highlights, education, courses, tech stack
  about.md          bio on the home page
  projects.json     project cards and project pages
  experience.json   experience timeline
  awards.json       awards list
  posts/*.md        blog posts (frontmatter: title, date, summary, tags, hidden)
static/             CSS, JS, images and favicons, copied into site/ as is
```

## Editing

1. Edit a file in `content/`.
2. Preview locally:
   ```sh
   python3 build.py
   python3 -m http.server -d site 8000   # open http://localhost:8000
   ```
3. Commit and push to `main`. Vercel rebuilds and deploys the site automatically (see `vercel.json`).

A blog post stays off the site while it has `hidden: true` in its frontmatter. The Blog page and nav link appear once at least one post is visible.
