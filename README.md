# sapnatayal.com

A Jekyll site hosted free on GitHub Pages. Edit locally in VS Code, push, and the live site rebuilds in about a minute.

## What lives where

| To change…                     | Edit                                         |
|--------------------------------|----------------------------------------------|
| About-me text and photo        | `index.html`, photo at `assets/images/about/photo.jpg` |
| Links (Scholar, email…)        | `_data/links.yml`                            |
| A project                      | `_projects/<name>.md`                        |
| Project images                 | `assets/images/projects/<name>/`             |
| Colours, fonts, spacing        | the `:root` block at the top of `assets/css/style.css` |
| Header / footer                | `_includes/header.html`, `_includes/footer.html` |

## Adding a project

1. Create `_projects/my-project.md`:

   ```markdown
   ---
   title: My Project
   subtitle: One line shown under the thumbnail
   order: 7                # position in the grid (lower = earlier)
   year: 2026
   role: Designer
   tags: [Craft, Textiles]
   cover: /assets/images/projects/my-project/cover.jpg
   cover_alt: What the cover image shows
   # layout: freeform      # uncomment for a fully custom page
   # hidden: true          # uncomment to hide from the grid while drafting
   ---

   Write the project here in Markdown.
   ```

2. Put images in `assets/images/projects/my-project/`.
3. Commit and push. It appears in the grid automatically.

**Images:** export at about 2000px on the long edge, JPEG or WebP at ~80% quality. Aim for under 500 KB each. Never commit raw camera files.

## Fonts

Inter is self-hosted in `assets/fonts/` (open-source, OFL licence). To change it:
1. Download a `.woff2` file of a font whose licence allows web use (Google Fonts, Fontshare, Velvetyne, Collletttivo…).
2. Put it in `assets/fonts/` and add an `@font-face` block at the top of `style.css`.
3. Change `--font-body` and/or `--font-display` in `:root`.

## Publishing workflow (VS Code only)

- **Source Control** panel (branch icon in the left sidebar): changed files appear there.
- Type a short message ("Add stained glass project") → **Commit** → **Sync Changes**.
- Live at https://sapnatayal.com about a minute later. Build status is on the repo's **Actions** tab on GitHub.

## Optional: local preview

Needs Ruby. Then, in VS Code's terminal:

```
bundle install        # first time only
bundle exec jekyll serve
```

Open http://localhost:4000. It refreshes on save. Stop with Ctrl+C.
