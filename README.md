# Tailwind Theme Shade Generator

A small, dependency-free web tool for creating Tailwind CSS v4 theme palettes from a set of base colors.

Enter a HEX value or use the native color picker to generate an OKLCH-based 11-step palette for each theme color. The app also produces a ready-to-copy `@theme` block, complete with a preview for every shade.

## Features

- Primary, secondary, accent, background, text, success, destructive, warning, and info defaults
- 6-digit HEX input with synchronized color pickers
- 11 shade stops per color: `10`-`50`, `base`, and `60`-`100`
- OKLCH color generation with sRGB gamut clamping
- Live shade previews
- Copy-to-clipboard support
- Responsive layout with no build step or dependencies

## Getting started

Open `index.html` in a browser, or serve the project with a local HTTP server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

The page starts with the following theme colors:

| Name | Default HEX |
| --- | --- |
| Primary | `#4F46E5` |
| Secondary | `#64748B` |
| Accent | `#DB2777` |
| Background | `#FFFFFF` |
| Text | `#111827` |
| Success | `#16A34A` |
| Destructive | `#DC2626` |
| Warning | `#D97706` |
| Info | `#0284C7` |

## Usage

1. Choose a color with one of the color pickers or enter a 6-digit HEX value.
2. Review the generated palette in the shade preview.
3. Click **Copy CSS** to copy the generated Tailwind theme block.
4. Paste the result into a CSS file that imports Tailwind CSS.

Example output:

```css
@import "tailwindcss";

@theme {
  --color-primary-10: #F3F1FF;
  --color-primary-20: #DDD9FF;
  --color-primary-30: #BDB7F6;
  --color-primary-40: #9C94E8;
  --color-primary-50: #7770D8;
  --color-primary-base: #4F46E5;
  --color-primary-60: #433BC8;
  --color-primary-70: #372FA9;
  --color-primary-80: #2B258A;
  --color-primary-90: #201B6B;
  --color-primary-100: #15134C;
  --color-primary: #4F46E5;
}
```

The `base` shade always preserves the exact entered HEX value. The `10`-`50` stops are lighter, while `60`-`100` are darker.

## Browser notes

The app uses the Clipboard API. Clipboard access works most reliably on localhost or HTTPS. When opened from a restrictive `file://` context, the interface may prompt you to use a local server.
