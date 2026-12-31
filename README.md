transab.org 
transab.org.uk
transab.co.uk

This site uses Zola to publish it: https://github.com/getzola/zola

Installation of Zola is here: https://www.getzola.org/documentation/getting-started/installation/

Once installed, clone this repo locally and run `zola serve` from the repo directory.

Changes committed to `main` are automatically published every 5 minutes.

We have a strict "No AI" policy, see [AGENT.md](AGENT.md).

This site is by trans people, for trans people... it's also a bit chaotic and we just welcome the mayhem as it's better to build a library that can be used to support and advise trans people than it is to be precious about how things should be: perfect being the enemy of good, and good enough will make a huge difference if we achieve just that much.

# Using Zola

Tested with Zola 0.23.6. The full docs: https://www.getzola.org/documentation/

## Preview

```sh
zola serve           # http://127.0.0.1:1111, reloads on save
zola serve --drafts  # the same, with drafts
zola check           # finds broken links, internal and external
```

No Zola? Fork and edit on GitHub. Every page on the site has an "Edit me" link to its source. To add a page, use "Add file" and type the whole path, slashes included. Commit and use a Pull Request to propose it be merged back.

## The site content structure

The folders in `content/` define the URLs.

The pattern we are using is `/<area of the website>/<geographic place, if applicable>/<item>/`.

Leave out the place if the content is globally applicable, or use ISO 2 letter country codes if needed https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2 . Use lower case and hyphens in file names.

Place may be multiple levels, i.e. US states, German cities, etc, i.e below the country use the full name: `california`, `berlin`.

Examples (may not yet exist in the repo):

| File | URL |
|---|---|
| `content/life-admin/_index.md` | `/life-admin/` |
| `content/life-admin/gb/_index.md` | `/life-admin/gb/` |
| `content/life-admin/gb/passport.md` | `/life-admin/gb/passport/` |
| `content/community/_index.md` | `/community/` |
| `content/community/online.md` | `/community/online/` |
| `content/community/de/_index.md` | `/community/de/` |
| `content/community/de/berlin/_index.md` | `/community/de/berlin/` |
| `content/community/de/berlin/nightclubs.md` | `/community/de/berlin/nightclubs/` |

Gotcha: You can't have a page named the same as a section, i.e. `/content/community/gb/london/_index.md` _AND_ `/content/community/gb/london.md` will both try to exist at the same URL and the build will fail.

The breadcrumb (at the top) and the footer are built from the folder structure.

## Sections

A section is a folder with an `_index.md`. Areas and places are sections. Without the `_index.md` the folder is not a section, and the footer won't list it. Its pages will still work, but have no breadcrumb.

```md
+++
title = "Germany"
sort_by = "title"
+++
```

`sort_by = "title"` puts everything in the section in alphabetical order, and is what you want almost everywhere just to keep things intuitive... we are not imposing an order of how to transition, we mostly want to help people find the support.

Gotcha: Don't use Zola's  `date` or `weight`: Zola drops the pages that don't from the list and it requires maintaining every page to ensure that they don't disappear from navigation.

Docs: https://www.getzola.org/documentation/content/section/

## Pages

Any other `.md` file is a page. The part between the `+++` lines is Zola's metadata, in [TOML](https://toml.io/).

In this example you would complete the metadata and then replace `Text goes here.` with the markdown content for the page.

```md
+++
title = "Passport"
updated = 2026-12-31

[taxonomies]
country = ["gb"]
transition-path = ["mtf", "ftm"]
+++

Text goes here.
```

Within the metadata:
* metadata names are lowercased
* Strings are "quoted", dates and numbers have no quotes
* `[taxonomies]` goes last, or the lines after it end up as part of the taxonomy.
  * `country` and `transition-path` list the page under `/country/` and `/transition-path/`. `country` uses the same ISO codes as the folders. `transition-path` is any of `mtf`, `ftm` and `non-binary`. Both are in lower case. The build fails on anything else, both lists are in `zola.toml`. Leave out what doesn't apply.

Docs: https://www.getzola.org/documentation/content/page/

## Drafts

```md
+++
draft = true
+++
```

A draft is not published. A draft section hides everything below it as well, so publishing a page means removing the line from the page and from every section above it.

It is hidden from the website only. This repository is public, and so is its history.

## Moving a page

Links to the old address ideally keep working, put aliases in the metadata of the page that replaces it:

```md
+++
aliases = ["life-admin/gb/old-name"]
+++
```

To send a whole section elsewhere, put this in the old section's `_index.md`:

```md
+++
redirect_to = "life-admin/gb"
+++
```

## Markdown

Zola uses [CommonMark](https://commonmark.org/help/), plus tables, footnotes, task lists and `~~strikethrough~~`. It is not GitHub's Markdown, so the preview on GitHub can differ. Alerts (`> [!NOTE]`), emoji codes (`:smile:`) and bare URLs as links don't work. Paste the emoji itself, and put a bare URL in angle brackets: `<https://example.org>`.

Don't repeat the title in the text. The `title` in the metadata is shown as the main heading of the page. Use `##` for headings within the text, and `###` for headings below those:

```md
+++
title = "Passport"
+++

## Documents you need

### Proof of name

## Fees
```

Zola runs content through its template engine first. Text containing `{{` or `{%` has to be wrapped to prevent being processed:

```
{% raw %}{{ like this }}{% endraw %}
```

Docs: https://www.getzola.org/documentation/content/overview/

## Links

Link to other pages with `@/` and the path of the file in `content/`. The build fails if the file doesn't exist. Markdown headings get an id from their text that will work in the URL: `## Fees` in markdown is `#fees` in the URL.

```md
[Passport](@/life-admin/gb/passport.md)
[Fees](@/life-admin/gb/passport.md#fees)
[GOV.UK](https://www.gov.uk/)
```

Docs: https://www.getzola.org/documentation/content/linking/

## Images

Turn the page into a folder, with the text in `index.md` (no underscore to prevent it becoming a section) and the image goes alongside it in the folder. The URL stays the same, but `@/` links to the page need the new path: `@/life-admin/gb/passport/index.md`.

```
content/life-admin/gb/passport/index.md
content/life-admin/gb/passport/form.png
```

Text in the square brackets is alt-text for people who can't see the image, this is REQUIRED and should describe the image.

```md
![Section 3 of the form, with the previous name filled in](form.png)
```

Images are published as they are. Before committing one:

- Consider removing the EXIF data.
  - Photos can contain the location they were taken at. `exiftool -all= -overwrite_original form.png` does it. Without the second option it leaves a copy of the original in the folder, and that gets published.
- Do not dox, not even if it's yourself as we cannot erase the history of publishing something.
  - Cover names, addresses, reference numbers and faces. Deleting the image later does not remove it from the history.
- Resize it so that the height and width are reasonable, i.e no greater than 1024 pixels on any size.
  - Nobody needs 80 megapixels of a nightclub to understand it's a nightclub.

An image used on many pages goes in `static/`. `static/map.png` is `/map.png`.

## When the build fails

Run `zola build` and read the error, which names the file. It is usually a missing quote or `+++` in the metadata, a broken `@/` link, or a stray `{{`.
