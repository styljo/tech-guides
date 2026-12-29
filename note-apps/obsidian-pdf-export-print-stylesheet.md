# Export to PDF in Obsidian — Clean Print Stylesheet (`pdf-export.css`)

**Last Reviewed:** 2026-11-26

To get clean, justified paragraphs (flush on both the left and right margins) when exporting PDFs — without altering your Markdown files or changing how Obsidian looks on screen — use an **Obsidian Print CSS snippet**.

This stylesheet (scoped inside `@media print` so it only affects PDF exports):

- Justifies paragraphs and list items while disabling automatic hyphenation (which would otherwise inject hyphens at line breaks and corrupt text when copy-pasting from the PDF)
- Keeps headings attached to the content below them so headings don't sit orphaned at the bottom of a page
- Wraps long code blocks cleanly inside the page margins so lines never clip off the edge

---

## 1. Create the Print CSS Snippet

1. In Obsidian, open **Settings** (`Ctrl+,` on Windows/Linux; `Cmd+,` on macOS) → **Appearance**.
2. Scroll down to **CSS snippets** and click the **folder icon** (**Open snippets folder**).
3. Create a new file named `pdf-export.css` inside that folder and paste the following CSS:

```css
@media print {
  /* Justify paragraphs and list items without auto-hyphenation */
  p,
  li {
    text-align: justify !important;
    text-justify: inter-word !important;
    line-height: 1.6 !important;
    hyphens: none !important;
    -webkit-hyphens: none !important;
  }

  p {
    margin-top: 0 !important;
    margin-bottom: 12pt !important;
  }

  li {
    margin-bottom: 6pt !important;
  }

  /* Keep headings attached to the content below them */
  h1,
  h2,
  h3,
  h4 {
    break-after: avoid !important;
    page-break-after: avoid !important;
    margin-top: 18pt !important;
    margin-bottom: 8pt !important;
  }

  /* Wrap long code blocks inside page margins and avoid splitting short blocks across pages */
  pre {
    white-space: pre-wrap !important;
    overflow-wrap: break-word !important;
    text-align: left !important;
    break-inside: avoid !important;
    page-break-inside: avoid !important;
    padding: 12pt !important;
    border: 1px solid #ccc !important;
  }

  pre code {
    white-space: pre-wrap !important;
    overflow-wrap: break-word !important;
  }
}
```

---

## 2. Enable the Snippet & Export to PDF

1. Return to **Settings → Appearance → CSS snippets** in Obsidian.
2. Click the **Reload snippets** (refresh) icon if `pdf-export` doesn't appear immediately, then **toggle `pdf-export` ON**.
3. Open the note you want to export, open the Command Palette (`Ctrl+P` / `Cmd+P`), and run **Export to PDF...** _(or click the top-right **`...`** menu → **Export to PDF...**)_.
4. Check the resulting PDF for clean page breaks and wrapped code blocks, and tweak any `pt` spacing values in `pdf-export.css` to taste.

---

## 3. Troubleshooting & Reverting

- **Styles didn't apply to the PDF?** Confirm `pdf-export` is toggled **ON** under **Settings → Appearance → CSS snippets**, and verify Windows didn't secretly save the file as `pdf-export.css.txt` (enable file extensions in File Explorer to check).
- **Nothing changed in Obsidian's normal editor view?** That's intentional — `@media print` only activates during PDF export / printing so your on-screen reading theme stays untouched.
- **Very long code blocks pushed to a blank page?** Remove `break-inside: avoid` and `page-break-inside: avoid` from `pre` if you have multi-page code blocks that need to split cleanly across pages.
- **Dark theme colors leaking into your PDF?** Obsidian normally switches to light mode for PDF export, though some community themes override it — if needed, add `body { background: #fff !important; color: #000 !important; }` inside `@media print { ... }`.
- **Disable or undo:** Simply toggle **`pdf-export` OFF** in **Settings → Appearance → CSS snippets** (or delete `pdf-export.css`).
