# Second Realm Fonts

[![Release](https://img.shields.io/github/v/release/secondrealm/fonts)](https://github.com/secondrealm/fonts/releases/latest)
[![License](https://img.shields.io/badge/license-OFL_1.1-green)](OFL.txt)

A collection of display typefaces by Eric Rhodes (Second Realm), available as free web and desktop fonts.

These typefaces are an extension of my artistic practice and an ongoing exploration of lettering, visual identity, and creative expression.

I drew the original BlockText and AlphaRealm alphabets by hand, then experimented with using AI to turn those drawings into working fonts. BlockText and AlphaRealm Handrawn came out of that experiment. [More about how I use AI](https://secondrealm.net/ai).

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

### Help Menu Ink Black

A heavy serif designed for The Help Menu masthead. Short descenders leave room for a tagline, and the full alphabet carries the same chunky shapes into headlines.

![Help Menu Ink Black specimen](font/help-menu-ink/specimen.png)

[Explore Help Menu Ink](font/help-menu-ink/) · [Download TTF](https://raw.githubusercontent.com/secondrealm/fonts/main/font/help-menu-ink/HelpMenuInk-Black.ttf) · [Download offline tester](https://raw.githubusercontent.com/secondrealm/fonts/main/font/help-menu-ink/Try-it.html)

## Downloads

Help Menu Ink is available directly from the repository. The v1.0.0 ZIP files contain the original two typefaces.

| Typeface | Desktop | Web | Download |
| --- | --- | --- | --- |
| BlockText | TTF, OTF | WOFF2 | [Download ZIP](https://github.com/secondrealm/fonts/releases/download/v1.0.0/BlockText-v1.0.0.zip) |
| AlphaRealm Handrawn | TTF | WOFF, WOFF2 | [Download ZIP](https://github.com/secondrealm/fonts/releases/download/v1.0.0/AlphaRealm-Handrawn-v1.0.0.zip) |
| Help Menu Ink Black | TTF | WOFF, WOFF2 | [Font files](font/help-menu-ink/) |
| v1.0.0 collection | All formats | All formats | [Download ZIP](https://github.com/secondrealm/fonts/releases/download/v1.0.0/Second-Realm-Fonts-v1.0.0.zip) |

Each package includes the font files, CSS stylesheets, visual specimens, documentation, and the SIL Open Font License 1.1.

[Latest release](https://github.com/secondrealm/fonts/releases/latest) · [Release history](https://github.com/secondrealm/fonts/releases) · [SHA-256 checksums](https://github.com/secondrealm/fonts/releases/download/v1.0.0/SHA256SUMS.txt)

Visit [secondrealm.net/fonts](https://secondrealm.net/fonts) to preview and experiment with BlockText and AlphaRealm Handrawn using the interactive type tester.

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
│   ├── blocktext/
│   │   ├── BlockText-Regular.otf
│   │   ├── BlockText-Regular.ttf
│   │   ├── BlockText-Regular.woff2
│   │   ├── font.css
│   │   ├── specimen.png
│   │   ├── README.md
│   │   └── OFL.txt
│   └── help-menu-ink/
│       ├── HelpMenuInk-Black.ttf
│       ├── HelpMenuInk-Black.woff
│       ├── HelpMenuInk-Black.woff2
│       ├── font.css
│       ├── specimen.png
│       ├── Try-it.html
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

WOFF2 is the recommended format for modern web browsers. Keep each family in its own directory and link the stylesheet for each one you use.

## Character Coverage & Compatibility

BlockText and AlphaRealm Handrawn are artistic display fonts derived from original hand-drawn alphabets. Lowercase characters map to uppercase letterforms.

These two fonts include numbers, common punctuation, and selected symbols. Accented characters are not currently supported, and kerning has not been manually tuned.

The BlockText and AlphaRealm Handrawn binaries have undergone technical validation using FontTools, FontBakery, OpenType Sanitizer, and FreeType. Some compatibility limitations remain, including potential font fallback in certain Windows applications.

Help Menu Ink Black includes 381 characters, with distinct lowercase letters, accented Latin letters and custom kerning. All three formats passed OpenType Sanitizer.

See the individual typeface documentation for detailed character coverage, design limitations, and compatibility notes.

- [BlockText documentation](font/blocktext/README.md)
- [AlphaRealm Handrawn documentation](font/alpharealm-handrawn/README.md)
- [Help Menu Ink documentation](font/help-menu-ink/README.md)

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
