# Bearded Junk Removal

## Local Development

To run the site locally:

1.  **Install Dependencies**:
    ```bash
    bundle install
    ```

2.  **Run the Server**:
    ```bash
    bundle exec jekyll serve --config _config.yml,_config_development.yml
    ```

3.  **View the Site**:
    Open [http://localhost:4000](http://localhost:4000) in your browser.

Using `_config_development.yml` ensures that the site uses `localhost` instead of the production domain, so CSS and JS load correctly.

## Adding a blog post

Create a Markdown file in `_posts/` named `YYYY-MM-DD-slug.md`. Posts are listed on `/blog/`, newest first, at the permalink `/blog/:title/`.

Front matter:

```yaml
---
layout: post
title: Post title
description: One-line summary used as the excerpt and meta description.
date: 2026-12-08
image: /assets/img/blog/example.webp
image_alt: Short description of the photo
image_width: 1200
image_height: 800
seo:
  type: BlogPosting
---
```

`image` is optional. When you include a photo, `image_alt`, `image_width`, and `image_height` are required. `seo.type` stays `BlogPosting` so the SEO tag's JSON-LD uses the same type as the post layout.

Save photos in `assets/img/blog/` as WebP, about 1200 pixels wide and under about 150 KB. The layout renders the front matter image above the fold with width and height attributes and `fetchpriority="high"`. Do not lazy-load that hero.

Any other image in the post body is below the fold. Give it width and height, and set `loading="lazy"`:

```markdown
![Alt text](/assets/img/blog/detail.webp){: width="1200" height="800" loading="lazy" }
```

Do not add JavaScript, comment widgets, embeds, fonts, or third-party requests to a post.

