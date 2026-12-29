---
layout: page
title: Technology Stack For Blog
modified: 2020-07-26
---

# Thinking Out Loud — Technology Stack

## 1. Core technology

| Layer | Technology | Version |
|---|---|---|
| Source control | Git | To confirm |
| Hosting | GitHub Pages | — |
| Static site generator | Jekyll | 3.9.0 |
| Programming language | Ruby | 3.1.7 |
| Dependency manager | Bundler | 2.3.27 |
| Theme | Minima | 2.5.1 |
| Markup | Markdown (Kramdown) | 2.3.1 |
| HTML | HTML5 | — |
| Styling | CSS3 | — |
| Mathematical typesetting | MathJax | 3.x |
| Redirect management | jekyll-redirect-from | 0.16.0 |
| RSS feed | jekyll-feed | 0.15.1 |
| SEO metadata | jekyll-seo-tag | 2.7.1 |
| Syntax highlighting | Rouge | 3.26.0 |
| Local development | Jekyll Serve | 3.9.0 |
| Ruby version management | rbenv | 1.3.2 |

## 2. Supporting technologies

| Component | Version |
|---|---|
| RubyGems | Bundled with Ruby 3.1.7 |
| OpenSSL | 3.5.9 (Homebrew) |
| libyaml | 0.2.7 |
| Readline | 8.3.6 |
| GitHub Pages gem | 223 |

## 3. Architecture

The blog uses a static-site architecture:

1. **Content:** Markdown posts, YAML configuration and images.
2. **Generation:** Jekyll processes the content using Ruby, Liquid templates, Kramdown and plugins.
3. **Output:** Static HTML, CSS, JavaScript and image files.
4. **Hosting:** GitHub Pages publishes the generated website.

## 4. Technology architecture diagram

```text
Content
  |
  | Markdown / YAML / Images
  |
  v
Jekyll 3.9.0 + Ruby 3.1.7
  |
  |-- Minima theme
  |-- Liquid templates
  |-- Kramdown
  |-- Jekyll plugins
  |
  v
Generated static website
  |
  | HTML / CSS / JavaScript / Images
  |
  v
GitHub Pages
  |
  v
https://dtinblack.github.io/
```

## 5. Development environment

- macOS on Apple Silicon
- Homebrew for supporting libraries
- rbenv for Ruby version management
- Ruby version pinned to `3.1.7` in `.ruby-version`
- Bundler 2.3.27 for dependency management
- Local development server started with:

```bash
bundle exec jekyll serve
```

## 6. Notes

- GitHub Pages gem 223 is the local compatibility package version, not the version of the GitHub Pages hosting service.
- Git version and exact MathJax version remain to be confirmed.
- The dependency versions are based on the current installed environment and Gemfile.lock.
