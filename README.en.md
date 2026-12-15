# imgbed

A personal image hosting repository used with [PicGo](https://github.com/Molunerfinn/PicGo).

[中文](README.md) | English

## What it's for

When writing articles, blog posts or docs, images go here and the text only carries links. That means:

- Images don't bloat the article folder, and they survive a machine change
- One URL works for the WeChat article, the blog and the notes
- Old articles stay traceable by topic instead of a pile of hash filenames

## Folder layout

Grouped by topic or article rather than dumped in the root:

```
imgbed/
├── gzh/                                # images for WeChat articles
├── OPPOA56电池鼓包换直供电自动开机模块/   # one topic, one folder
└── Docker安装Guacamole+MySQL.../        # tutorial screenshots
```

## PicGo settings

| Field | Value |
|---|---|
| Hosting | GitHub |
| Repo | `kenis1108/imgbed` |
| Branch | `main` |
| Path | `<article-name>/` |
| Custom domain | optional, jsDelivr: `https://cdn.jsdelivr.net/gh/kenis1108/imgbed@main` |

PicGo needs a GitHub token with `repo` scope.

## Notes

- This is a **public** repository — every uploaded image is world-readable. Never upload anything with personal data, addresses or ID documents.
- Never delete an image that an article already references; the article breaks. Add new files instead of removing old ones.
- The repo keeps growing and old blobs can't be reclaimed. If size becomes a problem, start a new repo rather than force-pushing.
