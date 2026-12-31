# D'Relmian Mixed · Regular · 1.106

A script typeface drawn from Eric Rhodes’s handwriting. Some letters share a stroke. Others sit close together with a small gap where the pen lifts. The shape of a letter can change with its neighbors.

![D'Relmian Mixed specimen](specimen.png)

## Files

- [TrueType](DRelmian-Mixed-Regular.ttf) and [OpenType](DRelmian-Mixed-Regular.otf) desktop fonts
- [WOFF2](DRelmian-Mixed-Regular.woff2) and [WOFF](DRelmian-Mixed-Regular.woff) web fonts
- [Web stylesheet](font.css)
- [Offline type tester](Try-it.html)

## Desktop

Install one desktop format. Use D'Relmian Mixed, Regular at normal spacing. Enable contextual alternates for the natural joins. Apps without OpenType support may show separate letters.

## Web

Keep both web fonts beside the stylesheet and link to it from your page.

```html
<link rel="stylesheet" href="font.css">
```

```css
.handwriting {
  font-family: "D'Relmian Mixed", cursive;
  font-weight: 400;
  letter-spacing: normal;
  font-variant-ligatures: contextual;
}
```

## Styles

- Mixed uses contextual alternates (`calt`) for joins and natural pen lifts.
- Continuous adds stylistic set 2 (`ss02`) to connect consecutive lowercase letters.
- Individual letters disables contextual alternates.

The font covers 256 encoded characters including the English alphabet, accented Latin letters, numbers, punctuation, currency, arrows and symbols. Try a handle and an email address to see the different forms of @.

## License

Copyright © 2026 Eric Rhodes (Second Realm). Distributed under the [SIL Open Font License 1.1](OFL.txt).
