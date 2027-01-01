# RSS-Bridge & CommaFeed Quick-Reference Guide

**Last Reviewed:** 2026-12-06  
**Related:** [RSS — Changedetection.io + CommaFeed on Docker](../docker/rss-changedetection-commafeed-setup.md)

A fast workflow for converting any webpage without an RSS feed into a clean Atom/RSS feed using **RSS-Bridge** and subscribing to it in **CommaFeed**.

---

## 1. Check for a Native Feed First

Before building a custom bridge, try pasting the website's **bare URL directly into CommaFeed** — it often auto-discovers hidden `<link rel="alternate" type="application/rss+xml">` feeds automatically.

If that doesn't work, test common built-in feed paths by appending one of these suffixes to the URL in your browser:

- `/feed/` _(WordPress sites)_
- `/rss`
- `/atom`
- `/feed.xml`

If raw XML code loads in your browser, copy that URL directly into CommaFeed without needing RSS-Bridge.

---

## 2. Extract CSS Selectors (10-Second Method)

If no native feed exists, inspect the webpage to grab two CSS selectors:

1. **Post Link Selector (Required):**
   - Right-click the **first announcement or article headline** → select **Inspect**.
   - Find the `<a href="...">` tag or its immediate parent (`<h2>`, `<h3>`, `<div>`) and note its `class="..."`.
   - Convert the class into a CSS selector by adding a dot (`.`) in front and targeting the `<a>` tag directly:

     ```css
     /* If <h2 class="blog-single-title"><a href="...">...</a></h2> */
     .blog-single-title a

     /* If the <a> tag itself has the class: <a class="blog-single-title" href="..."> */
     a.blog-single-title
     ```

   - **Multi-class gotcha:** If `class="..."` has spaces (e.g., `class="entry-title post-header"`), either pick the single most specific class (`.entry-title`) or join them with dots (`.entry-title.post-header`) — **never** leave a space, because `.entry-title post-header` looks for a child tag instead.
   - **Quick test:** Press `Ctrl+F` (`Cmd+F` on Mac) inside DevTools **Elements** and paste your selector to confirm it highlights *all* post links (and nothing else).

2. **Article Content Selector (Optional — pulls full text into CommaFeed):**
   - Open one of the articles, right-click the main body text → select **Inspect**.
   - Note the wrapper class around the body text (commonly `.entry-content`, `.post-content`, `article`, or `main`).

---

## 3. RSS-Bridge (`CSS Selector Bridge`) Setup

Open a public RSS-Bridge instance, search for **CSS Selector**, and fill in the fields *(note: many public instances disable or rate-limit the generic CSS Selector bridge — if yours doesn't list it, try another public instance or self-host RSS-Bridge via Docker. **Security note:** never pass private or token-authenticated URLs through a third-party public RSS-Bridge instance, and if self-hosting with the generic CSS Selector bridge enabled, keep the instance private/local so it cannot be abused as an open SSRF proxy)*:

| RSS-Bridge Field                       | What to Enter                                                                        | Example                                        |
| :------------------------------------- | :----------------------------------------------------------------------------------- | :--------------------------------------------- |
| **Site URL**                           | Exact webpage URL containing the list of posts                                       | `https://example.com/news/`                    |
| **Selector for article links**         | CSS selector targeting the post's `<a>` link tag directly (avoids duplicate matches) | `.blog-single-title a`                         |
| **Pattern for site URLs** _(Opt)_      | URL path segment shared by real posts (filters out menu/footer links)                | `/news/` or `/2026/`                           |
| **Selector to expand content** _(Opt)_ | Class of the full article body                                                       | `.entry-content`                               |
| **Content cleanup** _(Opt)_            | Comma-separated classes/tags to strip out                                            | `.sharedaddy, .jp-relatedposts, script, style` |
| **Title cleanup** _(Opt)_              | Repeating site suffix to strip from titles                                           | ` - Site Name`                                 |
| **Generate Feed**                      | Click **Atom** or **Mrss** at the bottom                                             | Copy the resulting URL from your address bar   |

---

## 4. Subscribe in CommaFeed

1. Click **`+` (Subscribe)** in the top-left sidebar.
2. Paste the generated RSS-Bridge URL into **Feed URL**.
3. **Manually type a short name** (under 128 characters) in the **Title** field.
4. Select a **Category** and click **Subscribe**.

---

## 5. Common Errors & Fixes

- **`No results for URL selector` (RSS-Bridge)**
  - **Cause:** The selector did not match any elements in the raw HTML.
  - **Fix:** Remove any `:nth-child(1)` index from your selector so it matches all posts. If the site loads articles via JavaScript, a basic PHP scraper cannot see them (use a browser-based tool like **Changedetection.io** instead).

- **`subscribe.req.title: size must be between 0 and 128` (CommaFeed)**
  - **Cause:** CommaFeed tried to auto-generate the feed title from a long URL-encoded string (e.g., non-Latin characters) and exceeded its 128-character limit.
  - **Fix:** Always enter a short custom title manually in CommaFeed's **Title** box before submitting.

- **`HTTP 403` or `Timeout` Error**
  - **Cause:** The target website's firewall blocks non-browser scraping requests.
  - **Fix:** Try another public RSS-Bridge instance or monitor the page with a headless browser watcher (**Changedetection.io** + Playwright/Chrome).
