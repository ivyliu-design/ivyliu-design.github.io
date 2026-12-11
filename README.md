# Ivy Liu | Notes & Ideas

A personal blog built with Jekyll and GitHub Pages.

## Publish the site

In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save. GitHub Pages will build and publish the site at [ivyliu-design.github.io](https://ivyliu-design.github.io).

## Write a post

Add a Markdown file under `_posts/` named `YYYY-MM-DD-your-title.md`. Start it with front matter:

```yaml
---
layout: post
title: "Your post title"
date: YYYY-MM-DD HH:MM:SS -0800
---
```

Write the post below the front matter and commit it to `main`. Jekyll will include it on the home page automatically.
