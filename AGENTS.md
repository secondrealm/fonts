# Second Realm Fonts for coding agents

## Add a typeface to a website

Inspect the target project’s static asset directory, public URL prefix, styling conventions and existing font declarations. If the request leaves the family or placement unclear, ask which typeface and elements to use. Preserve unrelated typography.

| Source directory | CSS family | Weight | Web files |
| --- | --- | --- | --- |
| [font/blocktext](font/blocktext/) | BlockText | 400 | BlockText-Regular.woff2 |
| [font/alpharealm-handrawn](font/alpharealm-handrawn/) | AlphaRealm Handrawn | 400 | AlphaRealm-Handrawn-Regular.woff2 and AlphaRealm-Handrawn-Regular.woff |
| [font/help-menu-ink](font/help-menu-ink/) | Help Menu Ink | 900 | HelpMenuInk-Black.woff2 and HelpMenuInk-Black.woff |
| [font/drelmian-mixed](font/drelmian-mixed/) | D'Relmian Mixed | 400 | DRelmian-Mixed-Regular.woff2 and DRelmian-Mixed-Regular.woff |

1. Copy the chosen family’s `font.css`, the web files listed above and its `OFL.txt` from [secondrealm/fonts](https://github.com/secondrealm/fonts) into one directory in the target site. Keep the original file names, capitalization, copyright notices and license. Keep each family in its own folder.
2. Serve those files from the website. Link the stylesheet in the document head or import it through the project’s existing CSS pipeline. Resolve the URLs in `font.css` relative to that stylesheet. Avoid duplicate font declarations and runtime requests to GitHub.
3. Apply the exact family and weight from the table, with normal style and a suitable fallback. These are display faces. Keep body text and navigation unchanged unless requested. Use the [README example](README.md#use-on-a-website) as a starting point.
4. Build and preview the site using its normal workflow. Check that the CSS and font requests return the intended files. Confirm the browser renders the requested font at the right weight. Inspect narrow and wide layouts for clipping, wrapping and missing glyphs. Check the fallback with the font request blocked.
5. Report changed files, where the license was copied, and what you verified. Deploy only when the user has requested publication. After deployment, verify the live page and its font URLs, including any subpath used by the site.

## Maintaining this repository

Keep the README examples and table above aligned with each family’s actual `font.css`. Preserve the spelling **AlphaRealm Handrawn** and the distinction between the **Help Menu Ink Black** face and its **Help Menu Ink** CSS family. Keep documentation changes separate from font artwork and release archives.
