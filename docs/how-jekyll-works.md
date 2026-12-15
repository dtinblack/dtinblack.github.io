# How Jekyll Works -- From Files to Published Blog

The easiest way to understand Jekyll is to think of it as a publishing
machine.

You write your blog using Markdown, HTML, CSS and configuration files.
Jekyll takes these files, combines them according to a set of rules and
produces the finished website.

The important distinction is that **Jekyll does not simply load every
file in sequence**. It processes different types of files in a
particular order, using layouts, includes, data and configuration to
assemble each page.

This guide uses the *Thinking Out Aloud* blog as its example.

## 1. The overall process

The process can be understood in five broad stages:

1.  **Configuration --- `_config.yml`**\
    Jekyll reads the site's configuration and settings.

2.  **Content and data**\
    Jekyll finds posts, pages and supporting data.

3.  **Layouts and includes**\
    Jekyll combines the content with the site's design and reusable
    components.

4.  **Assets**\
    CSS, images, JavaScript and other resources are made available.

5.  **Generated website**\
    Jekyll writes the finished HTML and supporting files, ready for
    publication.

This is a conceptual overview, not a literal sequence in which every
file is opened one after another.

## 2. What happens to the individual files?

Here is the role of the main folders and files in the repository.

  -----------------------------------------------------------------------
  File or folder                      What Jekyll does
  ----------------------------------- -----------------------------------
  `_config.yml`                       Reads site-wide settings, title,
                                      URL, plugins and exclusions.

  `_posts/`                           Finds blog articles and processes
                                      them.

  `_layouts/`                         Provides page structures and
                                      templates.

  `_includes/`                        Supplies reusable pieces of HTML.

  `_data/`                            Provides structured information,
                                      such as taxonomy data.

  `assets/`                           Holds CSS, images, JavaScript and
                                      other resources.

  `index.html`                        Builds the homepage.

  Individual `.md` pages              Converts Markdown into HTML.

  `docs/`                             Holds working documentation; it can
                                      be excluded from publication.
  -----------------------------------------------------------------------

Layouts and includes are not necessarily loaded in a fixed order. Jekyll
uses them when a page or another template refers to them.

## 3. Follow the process when someone visits the homepage

Assume the homepage is `index.html`.

### A. Start with the homepage

`index.html`

This contains the structure and content of the homepage.

### B. Apply the page layout

`_layouts/default.html`

This provides the overall HTML document structure, including elements
such as the page head, header and footer.

### C. Insert reusable components

`_includes/`

For example:

-   `header.html`
-   `navigation.html`
-   `footer.html`

These are inserted wherever the layout calls them using Liquid.

### D. Apply the styling

`assets/main.css`

The generated HTML refers to this stylesheet, which controls typography,
spacing, colours and presentation.

### E. Publish the result

Jekyll generates the finished homepage as:

`_site/index.html`

The browser then displays the generated page.

## 4. What happens when someone opens an individual blog post?

This is slightly different.

Suppose you have a post:

`_posts/2026-11-26-example.md`

The process is:

1.  Jekyll reads the post and its front matter (title, date, categories
    and tags).
2.  It converts the Markdown content into HTML.
3.  It looks at the `layout` specified in the post's front matter.
4.  It applies that layout, which may itself use the default layout.
5.  It inserts any required includes.
6.  It writes the finished HTML file into `_site`.

For example, a post might begin:

``` yaml
---
layout: post
title: An Example Article
date: 2026-11-26
categories: [mathematics]
tags: [computability]
---
```

The `layout: post` instruction tells Jekyll which layout to use.

That post layout might then refer to the default layout.

## 5. The overall build process

The following diagram shows the main stages. It is a simplified model
rather than a strict internal execution trace.

``` text
Jekyll build starts
       |
       v
1. Read _config.yml
       |
       v
2. Read and identify site files
       |
       +---- _posts/
       |
       +---- Pages (index.html etc.)
       |
       +---- _data/
       |
       v
3. Process each page and post
       |
       +---- Read front matter
       |
       +---- Process Liquid instructions
       |
       +---- Convert Markdown to HTML (where applicable)
       |
       v
4. Apply the specified layout
       |
       +---- _layouts/post.html
       |
       +---- _layouts/default.html
       |
       +---- _includes/ components
       |
       v
5. Generate finished HTML files
       |
       v
6. Copy static resources
       |
       +---- CSS
       +---- Images
       +---- JavaScript
       |
       v
7. Write everything into _site/
       |
       v
8. Publish the generated website
```

Jekyll can process pages independently, and includes are expanded when
referenced. Static resources are copied into the output rather than
being assembled into the HTML in the same way as layouts.

## 6. Keeping documentation separate

The `docs` folder is intended for notes about maintaining and developing
the blog, not for published articles.

For example:

``` text
thinking-out-aloud/
│
├── _config.yml
├── _posts/
├── _layouts/
├── _includes/
├── _data/
├── assets/
├── index.html
│
└── docs/
    ├── README.md
    ├── design-notes.md
    ├── maintenance.md
    └── site-structure.md
```

To ensure that the documentation folder is not copied into the generated
website, add this to `_config.yml`:

``` yaml
exclude:
  - docs/
```

If `_config.yml` already contains an `exclude` list, add `docs/` to that
existing list rather than creating a second `exclude` key.

## 7. The key idea

There are really three layers to understand:

  Layer       Responsibility
  ----------- ----------------------------
  Content     What you want to say.
  Templates   How you want it presented.
  Styling     How you want it to look.

Jekyll brings these three together to produce the website.

In short:

-   **Content** lives mainly in posts and pages.
-   **Templates** live in layouts and includes.
-   **Styling and presentation resources** live in assets.
-   **Configuration and supporting information** live in `_config.yml`
    and `_data/`.
-   **The finished website** is generated in `_site/`.

The source files are what you edit. The `_site` folder contains the
output produced by Jekyll; you generally should not edit those generated
files directly.
