# DSIL 2026

Research notes, tool guides, and project logs from KAIST DSIL.

Built with [Jekyll](https://jekyllrb.com/) and the [minima](https://github.com/jekyll/minima)
theme, hosted on GitHub Pages at <https://starlight345.github.io/dsil-blog/>.

## Local development

```bash
bundle install
bundle exec jekyll serve
# open http://localhost:4000/dsil-blog/
```

## Adding a post

Create `_posts/YYYY-MM-DD-title.md` with front matter:

```yaml
---
layout: post
title: "Post title"
date: YYYY-MM-DD
author: Seoyon Choe
categories: DSIL
tags: [2026]
---
```
