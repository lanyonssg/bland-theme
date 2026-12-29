# bland-theme
A bland theme to extend upon for Lanyon

It is a small, plain theme to use as it is, or to read and copy when you make
your own.

## Using it

In your site's `_config.yml`:

```yaml
name: My site
theme: https://github.com/lanyonssg/bland-theme.git
plugins:
  - https://github.com/lanyonssg/markdown-mistune.git
```

Markdown pages use the `default` layout unless they set another one. To show a
page's title as its heading, use `page`:

```yaml
---
title: About
layout: page
---
```

## What's in it

| File | What it does |
| --- | --- |
| `_layouts/default.html` | The HTML around every page: head, header, content, footer |
| `_layouts/page.html` | Adds the page's title as a heading, then uses `default` |
| `_includes/head.html` | `<head>`: page title, description and stylesheet |
| `_includes/header.html` | The site name, and links built from `site.pages` |
| `_includes/footer.html` | The footer |
| `assets/style.css` | All of the styling, with colours and width at the top |
| `_config.yml` | The plugins the theme needs |

Lanyon only takes `_layouts/`, `_includes/`, `assets/` and the `plugins` in
`_config.yml` from a theme. It ignores everything else, including this README.

## Code blocks

The theme brings in
[code-highlighter](https://github.com/lanyonssg/code-highlighter), so a code
block that names its language is coloured:

````markdown
```python
print("Hello")
```
````

The colours are the `--code-` ones at the top of `assets/style.css`.

## Settings

All are optional. Without a `name`, the header link says "Home".

| In `_config.yml` | |
| --- | --- |
| `name` | The site's name, in the header and the browser tab |
| `footer` | Footer text; HTML is allowed |
| `lang` | The site's language code, `en` by default |

| In a page's front matter | |
| --- | --- |
| `title` | The page's title, also used for its link in the header |
| `description` | The page's description for search engines |
| `nav: false` | Leaves the page out of the header links |

## Changing it

To change one part, put your own file at the same path in your site. For
example, a `_includes/footer.html` in your site replaces the theme's footer,
and the rest of the theme stays as it is.

To make a new theme, copy these files into a new git repository and set
`theme` to its URL. How themes work is described in
[Lanyon's README](https://github.com/lanyonssg/lanyon#themes).

Links start with `/`, so the site has to be served from the top of its domain,
not from a subdirectory.
