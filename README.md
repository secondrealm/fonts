# Second Realm Fonts

[![Release](https://img.shields.io/github/v/release/secondrealm/fonts)](https://github.com/secondrealm/fonts/releases/latest)
[![License](https://img.shields.io/badge/license-OFL_1.1-green)](OFL.txt)

A collection of original hand-drawn typefaces by Eric Rhodes (Second Realm), available as free web and desktop fonts.

These typefaces are an extension of my artistic practice and an ongoing exploration of lettering, visual identity, and creative expression.

I drew the original alphabets by hand, then experimented with using AI to turn those drawings into working fonts. BlockText and AlphaRealm Handrawn came out of that experiment. [More about how I use AI](https://secondrealm.net/ai).

**[Try the fonts — Interactive type tester](https://secondrealm.net/fonts)**

## Typefaces

### BlockText

A bold, geometric, hand-drawn typeface characterized by its blocky letterforms and structural simplicity.

![BlockText typeface specimen](font/blocktext/specimen.png)

- Version: 1.0.0
- Desktop: TTF, OTF
- Web: WOFF2

[Explore BlockText](font/blocktext/) · [Download ZIP](https://github.com/secondrealm/fonts/releases/download/v1.0.0/BlockText-v1.0.0.zip)

### AlphaRealm Handrawn

An expressive, irregular, hand-drawn typeface that embraces the imperfections and spontaneity of human mark-making.

![AlphaRealm Handrawn typeface specimen](font/alpharealm-handrawn/specimen.png)

- Version: 1.0.0
- Desktop: TTF
- Web: WOFF, WOFF2

[Explore AlphaRealm Handrawn](font/alpharealm-handrawn/) · [Download ZIP](https://github.com/secondrealm/fonts/releases/download/v1.0.0/AlphaRealm-Handrawn-v1.0.0.zip)

## Downloads

Both typefaces are available as free web and desktop fonts.

| Typeface | Desktop | Web | Download |
| --- | --- | --- | --- |
| BlockText | TTF, OTF | WOFF2 | [Download ZIP](https://github.com/secondrealm/fonts/releases/download/v1.0.0/BlockText-v1.0.0.zip) |
| AlphaRealm Handrawn | TTF | WOFF, WOFF2 | [Download ZIP](https://github.com/secondrealm/fonts/releases/download/v1.0.0/AlphaRealm-Handrawn-v1.0.0.zip) |
| Complete collection | All formats | All formats | [Download ZIP](https://github.com/secondrealm/fonts/releases/download/v1.0.0/Second-Realm-Fonts-v1.0.0.zip) |

Each package includes the font files, CSS stylesheets, visual specimens, documentation, and the SIL Open Font License 1.1.

[Latest release](https://github.com/secondrealm/fonts/releases/latest) · [Release history](https://github.com/secondrealm/fonts/releases) · [SHA-256 checksums](https://github.com/secondrealm/fonts/releases/download/v1.0.0/SHA256SUMS.txt)

Visit [secondrealm.net/fonts](https://secondrealm.net/fonts) to preview and experiment with both typefaces using the interactive type tester.

## Repository Structure

```text
fonts/
├── font/
│   ├── alpharealm-handrawn/
│   │   ├── AlphaRealm-Handrawn-Regular.ttf
│   │   ├── AlphaRealm-Handrawn-Regular.woff
│   │   ├── AlphaRealm-Handrawn-Regular.woff2
│   │   ├── font.css
│   │   ├── specimen.png
│   │   ├── README.md
│   │   └── OFL.txt
│   └── blocktext/
│       ├── BlockText-Regular.otf
│       ├── BlockText-Regular.ttf
│       ├── BlockText-Regular.woff2
│       ├── font.css
│       ├── specimen.png
│       ├── README.md
│       └── OFL.txt
├── CHANGELOG.md
├── CITATION.cff
├── OFL.txt
└── README.md
```

Each typeface directory contains the finished font files, a CSS stylesheet, a visual specimen, documentation, and a copy of the SIL Open Font License 1.1.

## Font Formats

| Format | Description |
| --- | --- |
| TTF | TrueType desktop font |
| OTF | OpenType desktop font |
| WOFF | Web Open Font Format |
| WOFF2 | Optimized Web Open Font Format |
| CSS | Web font integration stylesheet |
| PNG | Visual typeface specimen |

## Installation

### Desktop

Download the TTF or OTF file and install it using Font Book on macOS or your operating system's font manager.

For BlockText, install either the TTF or OTF version, not both.

### Web

Download the web font files and the accompanying `font.css` stylesheet. Place them in the same directory within your website project and reference the stylesheet in your HTML.

```html
<link rel="stylesheet" href="font.css">
```

Apply the typeface using the corresponding CSS font-family declaration.

```css
.blocktext {
  font-family: "BlockText", sans-serif;
}

.alpharealm {
  font-family: "AlphaRealm Handrawn", sans-serif;
}
```

WOFF2 is the recommended format for modern web browsers. When using both typefaces, keep their respective stylesheets and font files in separate directories and reference both stylesheets.

## Character Coverage & Compatibility

Both typefaces are artistic display fonts derived from original hand-drawn alphabets. Lowercase characters map to uppercase letterforms.

The fonts include numbers, common punctuation, and selected symbols. Accented characters are not currently supported, and kerning has not been manually tuned.

The font binaries have undergone technical validation using FontTools, FontBakery, OpenType Sanitizer, and FreeType. Some compatibility limitations remain, including potential font fallback in certain Windows applications.

See the individual typeface documentation for detailed character coverage, design limitations, and compatibility notes.

- [BlockText documentation](font/blocktext/README.md)
- [AlphaRealm Handrawn documentation](font/alpharealm-handrawn/README.md)

## Usage

You are free to use these fonts in personal and commercial projects, including artwork, websites, publications, and merchandise.

You may also modify and redistribute the fonts in accordance with the accompanying license.

The font software may not be sold by itself, and modified versions may not use the Reserved Font Names without explicit written permission.

## Copyright & Licensing

Copyright © 2026 Eric Rhodes (Second Realm).

The font software in this repository is licensed under the [SIL Open Font License 1.1](OFL.txt), with Reserved Font Names "BlockText" and "AlphaRealm Handrawn".

The license applies to the distributed font software. Original drawings and editable working files are not included in this release.

For more on my philosophy of copyright, appropriation, and creative freedom, visit [Copyright (or something like it)](https://secondrealm.net/copyright).

**Some rights reserved. Mostly out of habit.**

## About

Second Realm is the artistic pseudonym of Eric Rhodes (Second Realm), an artist, researcher, and designer exploring network art, emerging technology, and digital culture.

[secondrealm.art](https://secondrealm.art/)
