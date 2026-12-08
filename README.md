# Typora Resume Theme

A twin-theme set for Typora that works equally well for resumes, technical notes,
and formal reports.

- `resume.css` — light theme
- `resume-night.css` — dark theme
- `resume/` — bundled fonts (see below)
- `night/` — dark-mode helper styles imported by `resume-night.css`

## Fonts are bundled, nothing relies on your system

Every font is shipped with the theme, so documents render identically on any
machine. The font stacks contain no system font names at all.

| Family | Role | File | Variable axis |
| --- | --- | --- | --- |
| Noto Sans SC | body text and headings | `resume/noto-sans-sc.woff2` | `wght` 100–900 |
| Noto Serif SC | optional serif family (`--resume-serif`) | `resume/noto-serif-sc.woff2` | `wght` 200–900 |
| Inter | Latin text and headings | `resume/inter.woff2` | `wght` 100–900 |
| JetBrains Mono | code, inline code, `kbd` | `resume/jetbrains-mono.woff2` | `wght` 100–800 |

```css
--resume-sans:      "Resume Sans", "Resume Inter", sans-serif;
--resume-serif:     "Resume Serif", "Resume Inter", serif;
--resume-monospace: "Resume Mono", "Resume Sans", monospace;
```

Notes:

- Both CJK fonts are full variable fonts (20k+ CJK glyphs, no subsetting). Their
  default axis value is *extra light* (`wght` 100 / 200), so the theme sets
  `font-weight: 400` on `body` explicitly. Without it, text renders ultra-thin.
- Swapping to the serif body is a one-line change: point `--resume-sans` at
  `"Resume Serif", "Resume Inter", serif`.
- `serif` / `sans-serif` / `monospace` at the end of each stack are CSS generic
  keywords required by the spec. They are only reached if a font file fails to
  load, never on the normal path.

## Preview and PDF stay in sync

The screen layout and the exported PDF are the same layout at two scales:

| | Screen | PDF (A4) |
| --- | --- | --- |
| Base font size | 14 px | 12 px |
| Content width | 784 px | 178 mm (~673 px) |
| Width in `em` | 56 em | 56.08 em |

Because the ratio of content width to font size is preserved, lines break at the
same words in the preview and in the PDF.

Night exports **keep the dark background**. Browsers skip element backgrounds when
printing by default, which is why dark themes usually come out as white paper with
black text; this theme forces the background with `print-color-adjust: exact` and
paints `html`, `body`, `.typora-export`, `.typora-export-content` and `#write`, so
the page margins are dark too — what you see is what you export.

## Install

1. Download or clone this repository.
2. Copy **all four items** into Typora's theme folder:
   - `resume.css`
   - `resume-night.css`
   - the `resume/` folder (fonts)
   - the `night/` folder (dark-mode helpers)

   `resume/` holds the fonts. Without it Typora falls back to generic families,
   which changes the metrics and therefore the line breaks.
3. Restart Typora.
4. Pick `resume` or `resume-night` from the theme menu.

Theme folder locations:

```text
Windows   %APPDATA%\Typora\themes
macOS     ~/Library/Application Support/abnerworks.Typora/themes
Linux     ~/.config/Typora/themes
```

## Design notes

- 93 custom properties per theme; both themes define the same key set, so a
  colour change is a single edit in most cases.
- Heading scale `1.75 / 1.375 / 1.125 / 0.9375 / 0.875 rem`, body line-height
  `1.6`, heading line-height `1.3`. `h1` deliberately has no bottom border.
- Completed task items (`- [x]`) get a strikethrough driven by Typora's own
  `.task-list-done` class. The line colour is `currentColor` so it always matches
  the muted text colour. Typora renders task text as a bare text node of `<li>`,
  so an adjacency selector like `input:checked ~ *` matches nothing.
- Print rules avoid `break-inside: avoid` on potentially long blocks (quotes,
  alerts, long code). A block that is told not to split gets pushed whole to the
  next page, leaving large blank areas in the PDF; only short, atomic elements
  (table rows, images, headings) carry that constraint.
- All 47 foreground/background pairs meet WCAG AA, including translucent alert
  backgrounds measured after compositing.

## Licensing

The fonts are redistributed under the SIL Open Font License 1.1:

- Noto Sans SC / Noto Serif SC — © Adobe and Google, OFL 1.1
- Inter — © The Inter Project Authors, OFL 1.1
- JetBrains Mono — © The JetBrains Mono Project Authors, OFL 1.1
