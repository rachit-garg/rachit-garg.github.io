# rachit-garg.github.io

My personal site, live at **https://rachit-garg.github.io**. It's built with Jekyll and hosted on GitHub Pages.

## ✍️ Publish a new blog post (about 2 minutes, from the browser)

1. Open the `_posts` folder in this repo and click **Add file → Create new file**.
2. Name the file `YYYY-MM-DD-short-title.md`, for example `2026-12-01-spark-skew.md`.
3. Paste this template and write your post below it:

```markdown
---
layout: post
title: "Your post title"
description: "One sentence that shows in the blog list."
tags: [spark, data-engineering]
---

Your post in Markdown. Use ## for headings, ``` for code blocks, | for tables.
```

4. Click **Commit changes**. The post goes live in about a minute.

## ⚙️ Edit profile info
Open `_config.yml` to set your LinkedIn, email, résumé link or photo. Leave a value empty to hide that button.

## 📁 Structure
```
_config.yml        site settings + profile links
index.html         home: hero, about, experience, projects, skills, latest posts
blog.html          all posts, with search + tag filters
_posts/            ← one Markdown file per blog post
_layouts/          page templates (styles live in default.html)
```
