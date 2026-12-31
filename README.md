# RSSrd Parser Studio

**English** · [العربية](docs/README.ar.md) · [Deutsch](docs/README.de.md) · [Español](docs/README.es.md) · [فارسی](docs/README.fa.md) · [Français](docs/README.fr.md) · [עברית](docs/README.he.md) · [हिन्दी](docs/README.hi.md) · [Bahasa Indonesia](docs/README.id.md) · [Italiano](docs/README.it.md) · [日本語](docs/README.ja.md)  
[한국어](docs/README.ko.md) · [Nederlands](docs/README.nl.md) · [Polski](docs/README.pl.md) · [Português](docs/README.pt.md) · [Русский](docs/README.ru.md) · [ไทย](docs/README.th.md) · [Türkçe](docs/README.tr.md) · [Українська](docs/README.uk.md) · [Tiếng Việt](docs/README.vi.md) · [简体中文](docs/README.zh-CN.md) · [繁體中文](docs/README.zh-TW.md)

![RSSrd Parser Studio icon](icons/icon-128.png)

**Visual editor for article extraction templates for [RSSrd](https://github.com/ipbatman/RSSrd).**

Parser Studio helps configure web page processing for individual resources without manually examining HTML. The user selects the article container, marks unwanted blocks, checks the result and exports the rules to JSON. RSSrd uses this template when loading the full text of articles from the corresponding website.

The extension works in Google Chrome and Microsoft Edge based on Manifest V3. No separate server is required.

## Features

- Visual selection of the article body and elements to exclude.
- Navigation between parent and child HTML elements.
- Automatic generation of CSS selectors taking parent element context into account.
- Manual selector editing.
- Match count diagnostics and preview of the contents of detected containers.
- Refinement of overly broad selectors.
- Detection of conflicts between selected containers and excluded ancestors.
- Text preview using the current DOM and separately using the source HTML.
- Local draft storage for each domain.
- Import and export of templates in JSON v1 format.

## Installation

**Current version: 0.2.0.**

1. Extract the `RSSrd-Parser-Studio-v0.2.0.zip` archive into a separate folder. The archive contains only the browser extension, without the RSSrd Android application.
2. Open the extension management page:
   - Chrome: `chrome://extensions`;
   - Edge: `edge://extensions`.
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the `parser-studio` folder containing the `manifest.json` file.
6. If necessary, pin the RSSrd Parser Studio icon to the browser toolbar.

To update, replace the installed extension files with the new version, click the extension reload button and refresh the open web page.

A release in the official extension store is not yet available.

## Creating a template

### 1. Open an article

Go to the publication page of the desired resource and click the Parser Studio icon. The editor appears over the open page. Clicking the icon again or the close button disables the editor.

### 2. Configure the scope

Specify the template name, domains and URL path pattern.

| Field | Example | Purpose |
| --- | --- | --- |
| Name | Smart-Lab | Template name |
| Domains | `smart-lab.ru` | Exact hostnames |
| URL pattern | `/blog/news/*` | Section of the website to which the rule applies |

The `/*` pattern covers all paths on the website. If the resource uses different layouts for news and reviews, create separate template files for these sections.

### 3. Select the article body

1. Click **+ Article body**.
2. Hover over the main text and click the desired element.
3. If necessary, use the **↑ Parent** and **↓ Child** buttons to refine the block boundaries.
4. Click **Add**.

The extension generates a CSS selector and enters it in the “Article body” field. You can select multiple containers; nested matches should not duplicate the text.

### 4. Exclude unwanted blocks

Click **− Exclusion**, select an advertisement, recommendations, a login form or another unwanted element and click **Add**.

Repeat the action for the remaining blocks. You can also enter CSS selectors manually, one per line.

| Selector | What it selects |
| --- | --- |
| `.advertisement` | Elements with the advertisement class |
| `#login-form` | Element with the login-form ID |
| `form[action="/login/"]` | Forms with the specified action attribute |
| `div.topic > div.content` | The content container directly inside topic |

Exclusions apply within the selected content. If the excluded element is an ancestor of the selected container, the editor will suggest refining the selection for compatibility with RSSrd.

### 5. Check the selectors

In the **Selector check** section, the editor displays:

- the number of matches for each selector;
- detected containers and snippets of their text;
- included and excluded containers;
- exclusions that intersect with the article body;
- compatibility conflicts.

If a selector finds multiple blocks, use the **Keep only this block** button next to the desired container. The editor will try to find a more precise selector.

If there is an ancestor exclusion conflict, refine the article body selector or click **Exclude container directly**. Export is blocked while a conflict remains unresolved.

### 6. Check the result

Click **Preview** to see the text extracted from the current DOM of the page.

Then click **Source HTML**. The extension will attempt to reload the page without sending credentials and check the selectors against the retrieved HTML without executing JavaScript.

This is especially important for websites with dynamic layouts: some elements exist in the browser but are absent from the HTML retrieved by RSSrd.

Check the template on several publications from the resource. The draft is saved locally for the current domain.

### 7. Export JSON

Click **Export JSON**. The browser downloads a file such as `smart-lab.ru.rssrd.json`.

The editor blocks export if it detects an ancestor exclusion conflict, an empty result on the current page, or missing text in the source HTML that has already been checked. If there are multiple resulting containers, the extension will ask you to confirm the export.

To modify a previously created template, click **Import JSON** and select a file containing one rule in v1 format.

## Applying the template in RSSrd

In a version of RSSrd that supports custom templates:

1. Transfer the JSON file to your Android device.
2. Open **Settings → Parsing templates**.
3. Select **Import JSON**.
4. Specify the file and reload the full text of the article if this feature is available in your version of the application.

RSSrd matches the article's domain and path against the template rules, extracts the selected containers and removes excluded elements. If there is no suitable rule or usable result, the application may use the built-in automatic parser.

> Parser Studio does not replace RSSrd or modify the RSS feeds themselves. Using JSON requires a version of RSSrd that supports the v1 template format. The availability of re-parsing, backup and template management features depends on the version of the Android application.

## JSON v1 format

Example template for Smart-Lab:

```json
{
  "version": 1,
  "name": "smart-lab.ru",
  "hosts": ["smart-lab.ru"],
  "rules": [
    {
      "path": "/*",
      "body": ["div.topic > div.content"],
      "exclude": [
        "div.lock-card",
        "div.login-popup",
        "#login-form"
      ]
    }
  ]
}
```

| Field | Type | Purpose |
| --- | --- | --- |
| `version` | Number | Format version, currently 1 |
| `name` | String | Template name |
| `hosts` | Array of strings | Allowed hostnames |
| `rules` | Array of objects | Rules for website sections |
| `rules[].path` | String | URL path pattern |
| `rules[].body` | Array of strings | CSS selectors for content |
| `rules[].exclude` | Array of strings | CSS selectors for exclusions, may be empty |

Domains must match exactly. The `*` character in the path pattern matches any sequence of characters. URL query parameters and the fragment are not part of the pattern.

The current editor can import and export one rule at a time. JSON v1 allows multiple rules, but the editor does not overwrite a file containing multiple rules: it rejects such an import without data loss.

Examples:

- [General example](example.rssrd.json)
- [Smart-Lab template](smart-lab.example.rssrd.json)

## Troubleshooting common issues

### A login form appears in the article

On Smart-Lab, the general selector `div.content` matches both the article body and the login block.

Use a more precise selector:

```css
div.topic > div.content
```

In the diagnostics section, you can see both matches and keep the desired container. The additional exclusion `#login-form` is useful only when the corresponding block actually intersects with the selected article body.

### The text is present in the browser, but RSSrd does not retrieve it

Check the source HTML. If the publication loads via JavaScript or requires authentication, the structure of the HTML available to RSSrd may differ from the browser DOM. The template does not execute JavaScript or provide access to restricted content.

## VirusTotal verification

As of 31 December 2026, none of the 65 engines flagged the file as malicious. (0/65).

- [VirusTotal – 0/65](https://www.virustotal.com/gui/file/066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a?nocache=1)
- ZIP: `RSSrd-Parser-v0.3.0.zip` · 60,407 bytes
- SHA-256: `066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a`