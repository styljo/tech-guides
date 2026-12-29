# Export to PDF in Joplin — Clean Print Stylesheet (`userstyle.css`)

**Last Reviewed:** 2026-11-26

To get clean, justified paragraphs (flush on both the left and right margins) without altering your Markdown source files, add a **Joplin Print CSS snippet** to `userstyle.css`.

This stylesheet:

- Justifies paragraphs and list items while disabling automatic hyphenation (which would otherwise inject hyphens at line breaks and corrupt text when copy-pasting from the PDF)
- Keeps headings attached to the paragraph below them so headings don't sit orphaned at the bottom of a page
- Wraps long code blocks cleanly inside the page margins so lines never clip off the edge

---

## 1. Add the Print Stylesheet to Joplin

1. Open Joplin and go to **Tools** → **Options** (`Ctrl+,` on Windows/Linux; **Joplin → Settings** / `Cmd+,` on macOS) → **Appearance**.
2. Click **Show Advanced Settings** at the bottom of the page.
3. Under **Custom stylesheet for rendered Markdown**, click **Edit** _(creates and opens `userstyle.css` in your default text editor — you can see your exact profile folder path at the top of **Tools → Options → General**)_.
4. Paste the following snippet and save the file:

```css
@media print {
  /* Optional: hide Joplin's auto-injected note title if your notes already start with an # H1 */
  .exported-note-title {
    display: none !important;
  }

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

## 2. Restart Joplin & Export to PDF

1. **Fully quit and restart Joplin** (**File → Quit**, not just closing the window to the system tray) so Joplin reloads `userstyle.css`.
2. Open the note you want to export and go to **File → Export → PDF** _(or **File → Print**)_.
3. Check the resulting PDF for clean page breaks and wrapped code blocks, and tweak any `pt` spacing values in `userstyle.css` to taste.

---

## 3. Troubleshooting & Reverting

- **Changes didn't take effect?** Make sure you fully quit Joplin (**File → Quit**, check the system tray) and reopened it — Joplin does not hot-reload `userstyle.css`.
- **Want Joplin's note title back?** Remove or comment out the `.exported-note-title` block.
- **Very long code blocks pushed to a blank page?** Remove `break-inside: avoid` and `page-break-inside: avoid` from `pre` if you have multi-page code blocks that need to split cleanly across pages.
- **Dark theme colors leaking into your PDF?** Add `body { background: #fff !important; color: #000 !important; }` inside `@media print { ... }` to force clean black-on-white print output.
- **Undo completely:** Delete the `@media print { ... }` block from `userstyle.css`, save, and fully restart Joplin.
