# How to Add a Post

Edit `posts/posts.json` and append an entry to the array.

## 1. In-site Markdown post

1. Create `posts/<slug>.md` (supports standard Markdown, fenced code blocks, and LaTeX math via `$...$` / `$$...$$`).
2. Add an entry to `posts/posts.json`:

```json
{
  "slug": "my-post",
  "title": "My Post Title",
  "date": "2026-12-28",
  "tag": "Tech",
  "summary": "Optional one-line summary."
}
```

## 2. External link (another GitHub repo, Hugging Face Space, etc.)

No `.md` file needed — just add an entry with `url`:

```json
{
  "title": "The Ultra-Scale Playbook",
  "date": "2025-02-18",
  "tag": "Tech",
  "summary": "Optional one-line summary.",
  "url": "https://huggingface.co/spaces/nanotron/ultrascale-playbook"
}
```
