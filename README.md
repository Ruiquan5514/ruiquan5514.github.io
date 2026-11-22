# Website

Built with [Jekyll](https://jekyllrb.com/) and [al-folio](https://github.com/alshedivat/al-folio).

| To update     | Edit                       |
| ------------- | -------------------------- |
| Pages         | `_pages/`                  |
| Publications  | `_bibliography/papers.bib` |
| News          | `_news/`                   |
| Web CV        | `assets/json/resume.json`  |
| Site settings | `_config.yml`              |

To add a blog note, create `_posts/YYYY-MM-DD-short-title.md` with the following front matter and write the note below it. Use `deep-learning` or `reinforcement-learning` as the category to list it under that theme on the blog page.

```yaml
---
layout: post
title: "Title of your note"
categories: [deep-learning]
---
```

Set `index_summary` to an optional sentence under the paper title on the blog index, and `short_authors` to the abbreviated byline. To include a video preview, set `video` to the MP4 path and `video_poster` to its thumbnail path.

Run `npm run format:check` before committing. Merge content changes into `main` to trigger automatic deployment. The `gh-pages` branch is generated automatically.

[MIT License](LICENSE).
