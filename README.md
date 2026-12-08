# Typora Resume Theme

A twin-theme set for Typora that works equally well for resumes, technical notes,
and formal reports.

- `resume.css` — light theme
- `resume-night.css` — dark theme
- `resume/` — bundled font subsets (`Inter`, `JetBrains Mono`)
- `night/` — dark-mode helper styles imported by `resume-night.css`

## Design notes

Both themes share one token set (93 custom properties) and an identical selector
structure; the night theme only overrides colour values. This keeps the two
visually consistent and makes maintenance a single edit in most cases.

Typography is built on a modular scale of `1.75 / 1.375 / 1.125 / 1 / 0.9375 /
0.875 rem`, with `1.6` body line-height and `1.3` heading line-height.

## Preview and PDF stay in sync

The screen layout and the exported PDF are the *same* layout at two scales:

|                | Screen           | PDF (A4)          |
| -------------- | ---------------- | ----------------- |
| Base font size | 14 px            | 12 px             |
| Content width  | 784 px           | 178 mm (~673 px)  |
| Width in `em`  | 56 em            | 55.75 em          |
| Characters/line| ~78              | ~78               |

Because the ratio of content width to font size is preserved, lines break at the
same words in the preview and in the PDF.

Night exports **keep the dark background**. Browsers skip element backgrounds when
printing by default, which is why dark themes usually come out as white paper with
black text; this theme forces the background with `print-color-adjust: exact` and
paints `html`, `body`, `.typora-export`, `.typora-export-content` and `#write`, so
the page margins are dark too — what you see is what you export.

## Requirements

Typora 1.x on Windows, macOS, or Linux. Verified against Typora 1.12.4.

The bundled fonts are subsets (230 and 229 glyphs) covering Latin, common
punctuation, and the symbols used in prose and code. CJK text is rendered with
system fonts (`Noto Sans SC`, `Source Han Sans`, `PingFang SC`, `Microsoft YaHei`,
in that order), so no CJK font file is shipped.

## Install

1. Download or clone this repository.
2. Copy **all three items** into Typora's theme folder:
   - `resume.css`
   - `resume-night.css`
   - the `resume/` folder
   - the `night/` folder

   `resume/` holds the webfonts. Without it Typora silently falls back to system
   fonts, which changes the metrics and therefore the line breaks.
3. Restart Typora.
4. Pick `resume` or `resume-night` from the theme menu.

Theme folder locations:

```text
Windows   %APPDATA%\Typora\themes
macOS     ~/Library/Application Support/abnerworks.Typora/themes
Linux     ~/.config/Typora/themes
```

## Notes

- `night/cursor.png` and `night/cursor@2x.png` are inherited from Typora's default
  night theme and are unused by these styles; they are kept so the `night/` folder
  stays drop-in compatible.
- `.md-alert` blocks render Typora's built-in Octicons; no extra assets needed.
- Print rules avoid `break-inside: avoid` on potentially long blocks (quotes,
  alerts, code fences). Long blocks that are told not to split get pushed whole to
  the next page, leaving large blank areas in the PDF; only short, atomic elements
  (table rows, images, headers) carry that constraint.
