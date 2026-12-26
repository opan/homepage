# homepage

Personal site for opanmustopah.com: posts and projects. Built with
[Hugo](https://gohugo.io) v0.169.0 and a small theme in `layouts/` (no
third-party theme).

## Run

```bash
hugo server -D        # http://localhost:1313, -D shows drafts
hugo --gc --minify    # build into public/
```

## Write

- **Post:** `hugo new content posts/my-post/index.md` (the folder holds any images;
  use `{{< figure src="photo.jpg" caption="…" >}}`). It starts from `archetypes/posts.md`
  with `description`, `tags` and a commented `lang: id`. Write Markdown, then remove
  `draft: true`. `description:` is the search snippet and link-preview text (defaults to
  the post's opening lines). `lang: id` sets `<html lang>`, `og:locale` and the structured
  data's language for posts in Indonesian. Posts end with share links (`layouts/_partials/share.html`).
- **Project:** add `content/projects/<name>/index.md` with `title`, `tagline`,
  `weight` (order), `live`, `repo`, `stack`, and a `cover.png` screenshot.
- **About text:** `content/_index.md`. Avatar: `assets/images/avatar.jpg`.
- **Contact address:** `[params.contact]` in `hugo.toml` (forwarded by Cloudflare Email Routing).

## Writing checklist

Before publishing a post:

- [ ] `description:` of one or two sentences, under ~155 characters, saying what the reader gets.
- [ ] A specific title: what the post is about, not a teaser.
- [ ] Tags lowercase, reusing existing ones (see `/tags/`); one spelling per topic.
- [ ] `lang: id` if the post is in Indonesian.
- [ ] Link to related posts or project pages where it fits, and from older posts back to it.
- [ ] After it is live: share it where people will see it. Links from other sites matter most
  for search. Optionally request indexing for the URL in Search Console.

`hugo` (and the CI build log) warns about published posts with no description, a description
over 160 characters, no tags, or a tag that isn't lowercase (`layouts/_partials/post-checks.html`).
Warnings never fail the build.

## Layout

| Path | |
|---|---|
| `layouts/baseof.html` | page shell: head, nav, footer |
| `layouts/home.html` | intro, latest posts, projects |
| `layouts/page.html`, `section.html` | posts and generic pages |
| `layouts/projects/` | project cards and pages |
| `assets/css/main.css` | all styles; light/dark via `prefers-color-scheme` |
| `assets/css/syntax.css` | code highlighting, from `hugo gen chromastyles` |

## Deploy

`.github/workflows/deploy.yml` builds the site on every push and pull request,
and on pushes to `main` deploys `public/` to a Cloudflare Worker with static
assets (`wrangler.jsonc`), served on opanmustopah.com. Deploying needs two repository secrets:
`CLOUDFLARE_API_TOKEN` (from the "Edit Cloudflare Workers" token template) and
`CLOUDFLARE_ACCOUNT_ID`. Without them the workflow only builds.

Hugo and Wrangler versions are pinned in the workflow's `env`; bump them there.
