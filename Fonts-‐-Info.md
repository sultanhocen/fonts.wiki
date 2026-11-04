Fonts — Documentation

Welcome to Fonts, a curated and continuously growing collection of digital typefaces and font resources in multiple formats.

This repository is designed to help developers, designers, typographers, and creators discover, organize, access, and use fonts across websites, applications, software, documents, and creative projects.

---

1. #About

Fonts is a centralized collection of typefaces covering different styles, families, weights, and formats.

From modern sans-serif and elegant serif fonts to display, monospace, handwritten, and decorative typefaces, the repository aims to provide an organized resource for diverse typography needs.

2. #Objectives

- Build a comprehensive font collection.
- Support multiple font file formats.
- Organize fonts by family, style, and category.
- Provide accessible font resources.
- Maintain consistent directory structures.
- Support web, desktop, mobile, and print projects.
- Include font metadata and licensing information where available.
- Encourage community contributions.

3. #Font-Categories

Category| Description
Sans Serif| Clean, modern, and minimal typefaces
Serif| Traditional typefaces with decorative strokes
Monospace| Fixed-width fonts for coding and technical content
Display| Decorative fonts for headlines and branding
Handwriting| Handwritten and script-style typefaces
Script| Calligraphic and connected lettering
Rounded| Soft and rounded typography
Condensed| Narrow and space-efficient typefaces
Slab Serif| Serif fonts with block-like terminals
Blackletter| Gothic and traditional lettering
Pixel| Pixel-based digital typefaces
Variable| Fonts supporting adjustable design axes
Symbol| Fonts containing symbols and special characters
Multilingual| Fonts supporting multiple writing systems

4. #Supported-Formats

The repository may include fonts in different formats.

Format| Description
TTF| TrueType Font
OTF| OpenType Font
WOFF| Web Open Font Format
WOFF2| Compressed Web Open Font Format
TTC| TrueType Collection
OTC| OpenType Collection
EOT| Embedded OpenType
FON| Windows Font
PFB| Printer Font Binary
PFM| Printer Font Metrics
PFA| Printer Font ASCII
BDF| Bitmap Distribution Format
PCF| Portable Compiled Format
FNT| Font Resource File
SFD| FontForge Source
UFO| Unified Font Object
VFB| FontLab Source Format

Availability depends on the original font source and its distribution permissions.

5. #Repository-Structure

Fonts are organized into folders to make browsing and management easier.

Example:

fonts/
│
├── sans-serif/
│   ├── roboto/
│   │   ├── Roboto-Regular.ttf
│   │   ├── Roboto-Bold.ttf
│   │   └── Roboto-Italic.ttf
│   │
│   └── open-sans/
│
├── serif/
├── monospace/
├── display/
├── handwriting/
├── script/
├── rounded/
├── condensed/
├── variable/
├── multilingual/
├── symbol/
├── bitmap/
└── other/

The actual directory structure may evolve as the collection grows.

6. #Font-Families-and-Styles

A font family may contain multiple styles and weights.

Common font weights include:

Weight| Value
Thin| 100
Extra Light| 200
Light| 300
Regular| 400
Medium| 500
Semi Bold| 600
Bold| 700
Extra Bold| 800
Black| 900

Common styles include:

- Regular
- Italic
- Oblique
- Bold
- Bold Italic
- Light
- Medium
- Semi Bold
- Condensed
- Expanded

Not every font family includes all weights and styles.

7. #Using-Fonts

Fonts can be installed or integrated into different platforms and projects.

CSS — WOFF2

@font-face {
    font-family: "Custom Font";
    src: url("./fonts/custom-font.woff2") format("woff2");
    font-weight: 400;
    font-style: normal;
    font-display: swap;
}

body {
    font-family: "Custom Font", sans-serif;
}

CSS — TTF

@font-face {
    font-family: "Custom Font";
    src: url("./fonts/custom-font.ttf") format("truetype");
    font-weight: 400;
    font-style: normal;
}

HTML

<style>
@font-face {
    font-family: "Custom Font";
    src: url("fonts/custom-font.woff2") format("woff2");
}

body {
    font-family: "Custom Font", sans-serif;
}
</style>

React

function App() {
  return (
    <div style={{ fontFamily: "Custom Font, sans-serif" }}>
      Typography example
    </div>
  );
}

export default App;

Desktop Applications

TTF and OTF fonts can generally be installed through the operating system's font installation process, subject to platform support and licensing.

8. #Installing-Fonts

Windows

1. Download the font file.
2. Open the TTF or OTF file.
3. Select Install.
4. Restart the application if necessary.

macOS

1. Download the font file.
2. Open it using Font Book.
3. Select Install Font.
4. Restart the application if necessary.

Linux

Fonts can be installed for an individual user by placing supported font files in:

~/.local/share/fonts/

Refresh the font cache where required:

fc-cache -f -v

Android

Font installation and custom font support depend on the Android version, application, and available font management tools.

9. #Variable-Fonts

Variable fonts allow multiple design variations to be stored within a single font file.

Common variable axes include:

- Weight ("wght")
- Width ("wdth")
- Slant ("slnt")
- Italic ("ital")
- Optical Size ("opsz")

Example:

@font-face {
    font-family: "Variable Font";
    src: url("./fonts/variable-font.woff2") format("woff2");
    font-weight: 100 900;
}

.heading {
    font-family: "Variable Font", sans-serif;
    font-weight: 650;
}

Variable font support depends on the font and the rendering environment.

10. #Font-Naming-Conventions

Use consistent and descriptive file names.

Recommended examples:

Roboto-Regular.ttf
Roboto-Bold.ttf
Roboto-Italic.ttf
Roboto-BoldItalic.ttf
Roboto-Variable.woff2
OpenSans-Light.ttf
OpenSans-SemiBold.ttf

Guidelines:

- Use the official font family name.
- Include the style or weight where appropriate.
- Preserve original file extensions.
- Avoid unnecessary spaces.
- Use hyphens for readability.
- Do not rename files in a way that misrepresents their contents.

11. #Font-Metadata

Where available, include useful font information:

Field| Description
Family| Font family name
Designer| Original designer
Foundry| Font foundry or publisher
Version| Font version
Format| File format
Weight| Font weight
Style| Font style
Language| Supported languages
License| Usage and distribution license
Source| Original source or download page

Metadata helps users identify and understand each font.

12. #Multilingual-Support

The collection may include fonts supporting different languages and writing systems.

Examples include:

- Latin
- Arabic
- Persian
- Urdu
- Sindhi
- Cyrillic
- Greek
- Devanagari
- Bengali
- Chinese
- Japanese
- Korean

Language support varies by font. Always check the font's character coverage before using it in multilingual projects.

13. #Font-Quality-Guidelines

Every font submission should follow these guidelines:

- Use valid and readable font files.
- Preserve original font data.
- Avoid corrupted or incomplete files.
- Include available metadata.
- Maintain original family and style information.
- Avoid unnecessary duplicate files.
- Include license information.
- Organize files into appropriate directories.
- Verify that the font opens correctly.

14. #Contribution-Guidelines

Contributions are welcome from designers, developers, typographers, and the community.

To contribute:

1. Fork the repository.
2. Select the appropriate font category.
3. Create a folder for the font family.
4. Add the font files in their original formats.
5. Include available metadata and license information.
6. Verify that the files are valid.
7. Submit a pull request.

Only contribute fonts that you are legally permitted to redistribute.

15. #Licensing-and-Copyright

Fonts are software and creative works that may be protected by copyright and other intellectual property rights.

Different fonts may have different licenses, including:

- SIL Open Font License (OFL)
- Apache License
- GNU General Public License (GPL)
- MIT License
- Proprietary commercial licenses
- Freeware licenses
- Personal-use licenses

A font being free to download does not automatically mean it can be redistributed or used commercially.

Before using or redistributing any font, review its original license and permissions.

The inclusion of a font in this repository does not transfer ownership or grant additional rights.

16. #Reporting-Issues

Open a GitHub issue to report:

- Missing font files.
- Corrupted font files.
- Incorrect family information.
- Missing font weights.
- Incorrect file formats.
- Duplicate font families.
- Licensing or attribution concerns.
- Installation or rendering problems.

Include the font name, relevant file path, and a clear description.

17. #Future-Development

Potential improvements include:

- Expanding font family collections.
- Adding more international typefaces.
- Creating font preview galleries.
- Adding searchable font metadata.
- Improving category organization.
- Adding automated font validation.
- Including variable font collections.
- Building an online font directory.
- Adding license and source documentation.
- Publishing versioned collections.

These are potential future improvements, not necessarily existing features.

18. #FAQ

What is Fonts?

Fonts is a repository containing digital typefaces in multiple file formats.

Which formats are supported?

The collection may include TTF, OTF, WOFF, WOFF2, TTC, OTC, EOT, and other font formats.

Can I use these fonts on websites?

Yes, where the font license permits web embedding and distribution.

Can I use fonts in commercial projects?

It depends on the individual font license. Check the license before commercial use.

Can I contribute fonts?

Yes, provided you have permission to redistribute them.

Are all fonts free?

Not necessarily. Each font may have its own licensing conditions.

Can I request a font?

Yes. Open a GitHub issue with the font family name and relevant details.

What are variable fonts?

Variable fonts contain adjustable design axes, allowing multiple styles and weights within one font file.

---

#Project Links

- "GitHub Repository" (https://github.com/sultanhocen/fonts)
- "Report an Issue" (https://github.com/sultanhocen/fonts/issues)
- "Submit a Contribution" (https://github.com/sultanhocen/fonts/pulls)

---

Fonts

Typography resources for every digital experience.

© Fonts. All fonts remain the property of their respective creators and rights holders.