---
share: true
title: How to Use obsidian-page
author: Erich L Foster
email: erichlf AT gmail DOT com
date: 2026-12-13 Sun
tags:
- obsidian
- markdown
- static-site
- python
category: blog
permalink: /blog/2026/12/13/how-to-use-obsidian-page/
description: How I build this site from an Obsidian vault with obsidian-page
keywords: obsidian, markdown, static site, python
updated: '2026-12-13'
---

**TL;DR:** [obsidian-page](https://github.com/erichlf/obsidian-page) is a Python CLI that builds a static site straight from an Obsidian vault. It keeps the org-page themes, URLs, indexes, RSS feed, and two-branch GitHub Pages publish flow. This site is built with it.

Note: I am using Linux, and the commands below assume a Unix shell and git.

This site started on org-page. I wrote posts in org-mode, org-page turned them into HTML, and a second branch held the result. Then I moved my notes to Obsidian. I did not want to keep Emacs around just to publish the site, so I wrote `obsidian-page`. It reads the vault directly, and the output still uses the org-page themes, URLs, indexes, RSS feed, and two-branch publish flow. This post is built with it.

## The Problem:

The problem was not rendering Markdown. Plenty of tools do that. The problem was everything around it. I wanted to keep the theme, the `/blog/YYYY/MM/DD/title/` URLs, the tag and category pages, and the RSS feed. I also wanted the publish step to keep committing the HTML to its own branch, because that is what GitHub Pages was already serving.

## The Fix:

`obsidian-page` reads the Obsidian vault, renders CommonMark with `markdown-it-py`, and renders the old mustache themes with `chevron`. The vault is the only input. There is no org parser in the build.

## Install

It is a Python package, so the first thing to do is install it. You need Python 3.11 or newer and git.

```sh
pip install "obsidian-page @ git+https://github.com/erichlf/obsidian-page.git"
```

If you want to work on the tool itself, clone the repository and use `uv`. That is how I run it:

```sh
uv sync
uv run obsidian-page --help
```

There is no Emacs, pandoc, or Node in the runtime path.

## Create Your Site:

To start a new site run

```sh
obsidian-page new-site my-site
cd my-site
obsidian-page preview
```

`new-site` writes a `site.toml`, an `index.md`, and an `about.md`. The preview command builds the site into a temporary directory and serves it at <http://127.0.0.1:8000/>, so you can see the theme before you write anything.

Here is the vault layout:

```text
my-site/
  site.toml
  index.md
  about.md
  blog/
    My Post.md
  recipes/
    Soup.md
  assets/
```

Every Markdown file becomes a page unless it sets `share: false` or is the `README.md` at the root. `index.md` becomes `/` and `about.md` becomes `/about/`. Everything else goes to its `permalink`.

## Write a Post:

I let the CLI create the file for me.

```sh
obsidian-page new blog "My Post"
```

That writes `blog/My Post.md` with the frontmatter filled in:

```yaml
---
share: true
title: My Post
author: Erich L Foster
email: erichlf AT gmail DOT com
date: 2026-12-13
tags:
- blog
category: blog
permalink: /blog/2026/12/13/my-post/
---
```

`permalink` is where the page will be written. If you leave it out, the build makes one from the category's URI template. The pages I migrated from org-page keep their old URLs in this field, which is why the recipes are still under `/Recipes/...`.

`date` and `updated` take a date like `2020-08-25 Tue`. The weekday is optional. If you do not set `updated`, the build uses the last git change to the file.

There are a few other fields you might want. `description` becomes the RSS summary and meta description. `keywords` becomes the meta keywords. `toc: true` adds a table of contents. Tags become tag pages and links in the tag index. If you set `share: false`, the file stays in the vault and out of the site.

The body is CommonMark. Obsidian syntax also works: `[[wikilinks]]`, `![[embeds]]`, `==highlight==`, `%%comments%%`, and callouts. I always give fenced code blocks a language. They come out as `<pre class="src src-LANG">`, so the old themes still style them.

## Configure the Site:

`site.toml` lives at the root of the vault. The config for this site is longer, but the parts I change most look like this:

```toml
[site]
title = "That Stuff I Found Along the Way"
domain = "https://erichlf.github.io"
author = "Erich L Foster"
email = "erichlf AT gmail DOT com"
theme = "mdo"
default_category = "blog"
timezone = "America/New_York"

[categories.blog]
uri_template = "/blog/%y/%m/%d/%t/"
category_index = true
show_meta = true
show_comment = false

[categories.recipes]
uri_template = "/recipes/%t/"
category_index = true
show_meta = true
show_comment = false
```

The `uri_template` tokens are `%y` for the year, `%m` and `%d` for the month and day, `%t` for the title slug, and `%f` for the file name. The bundled themes are `emacs_love`, `kactus`, `kd_mdo`, `mdo`, `phaer`, and `wy`. I use `mdo` because that is what this site used with org-page.

`timezone` sets the zone for the RSS dates.

This site has comments off. obsidian-page supports [giscus](https://giscus.app), which stores comments in GitHub Discussions, and the older Disqus hooks. Set `show_comment = true` and add the matching `[comments]` table to turn either one on.

## Preview and Build

`preview` is the command I use most.

```sh
obsidian-page preview
```

It rebuilds every time you start it, so stop it and start it again after an edit.

When I want the files for a deploy, I run

```sh
obsidian-page build -o public
```

`build` writes the same files as the preview, but to the directory you give it. `--clean` empties that directory first.

## Publish Your Site:

I publish with GitHub Actions. I do not like publishing from my laptop, and this way a push to `source` updates the site. The workflow is

```yaml
name: Publish

on:
  push:
    branches: [source]
  workflow_dispatch:

permissions:
  contents: write

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: source
          fetch-depth: 0
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install "obsidian-page @ git+https://github.com/erichlf/obsidian-page.git"
      - run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          obsidian-page publish --push
```

The job checks out `source`, installs `obsidian-page`, and runs `publish --push`. You can also start it from the Actions tab. I keep the workflow on both branches so a manual run works no matter which branch is selected.

`publish` does the work in a temporary worktree of the HTML branch, so it never switches branches under you. It rebuilds the site, commits the result, and pushes it with `--push`. It keeps the list of generated files in `.obsidian-page-manifest.json` so it can remove pages you deleted. Files you keep by hand, such as `README`, `src/`, and `.github/`, are left alone.

If you need to publish locally, run `obsidian-page publish` without `--push`. That commits on your local HTML branch and leaves it there. Add `--dry-run` to see what would change without committing anything.

## Migrating an org-page Site:

I did not want to convert 100 posts by hand, so I added `tools/migrate.py` to the repository. Clone the repository and run the script. It reads the old `#+URI` values from the site repository's git history, converts the org bodies to CommonMark, and fills in the frontmatter the build needs. Point it at a copy of the vault and the old repository:

```sh
python tools/migrate.py path/to/vault --git-repo path/to/old-site --write
```

The migration is a one-time development tool. The build never parses org syntax.

One thing to know if you do this: the migration uses each recipe's own date, which is the day it was added to the recipes repository, so a recipe shows the day it was added, not the last time I changed it. The blog and about pages use the first commit that added the file.

## Conclusions:

Moving the site to `obsidian-page` took Emacs out of the publishing path. The site still looks the same, the recipe and blog links I had already shared still work, and I can write a post in Obsidian and push it. That was the point.

The source and the full command reference are at <https://github.com/erichlf/obsidian-page>.
