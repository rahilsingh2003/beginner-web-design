# Module 4 - Asset Inventory

**Project:** Beginner's Guide to Web Design  
**Course:** GIT 414

## 1. Asset Overview

My website is a five-page educational resource about HTML, CSS, responsive design, and accessibility.

Most of the existing visual examples are made with HTML and CSS instead of downloaded image files. For Module 4, I added an original SVG diagram to the homepage.

I chose to keep the media simple because the website is mainly focused on explaining beginner web design concepts.

## 2. Media and Font Inventory

| Asset | Location | Source / Provenance | Purpose | Accessibility and Optimization |
|---|---|---|---|---|
| Webpage anatomy SVG | images/webpage-anatomy.svg | Original SVG created for this project; no third-party graphics | Explain a webpage's header, main content, and footer | Meaningful HTML alt text, SVG title and description, figure caption, and reserved dimensions |
| HTML structure diagram | html-basics.html | Original HTML/CSS diagram | Explain headings, paragraphs, and links | Descriptive ARIA label; no external image download |
| Narrow/wide layout diagram | responsive-design.html | Original HTML/CSS diagram | Compare stacked and side-by-side layouts | Descriptive ARIA label; flexible CSS layout |
| Mobile, tablet, desktop mini-grids | responsive-design.html | Original HTML/CSS diagrams | Show one-, two-, and three-column layouts | Informative ARIA labels and nearby explanations |
| Flexible image diagram | responsive-design.html | Original HTML/CSS diagram | Show images at different display widths | Descriptive ARIA label; no external image download |
| Body and heading fonts | css/styles.css | System fonts supplied by the visitor's operating system | Readable text throughout the website | Fallback font stack; no web font download |
| Code font | css/styles.css | System monospace fonts | Make HTML and CSS examples easier to read | Monospace fallback stack and contained scrolling |

The original SVG and CSS diagrams do not contain downloaded photographs, icons, or third-party illustrations.

No separate third-party graphic license is required for these original project assets. The website does not redistribute font files.

## 3. SVG Image Details

**File:** images/webpage-anatomy.svg

**Format:** SVG  
**Intrinsic dimensions:** 960 × 600  
**Aspect ratio:** 8:5  
**File size:** 2,252 bytes (approximately 2.2 KB)

The image is a simple vector illustration. SVG is appropriate because it contains basic shapes and labels that need to remain clear at different sizes.

I did not create multiple raster versions because the SVG can scale without the same resolution limitations as JPEG or PNG.

The HTML image element declares its width and height so the browser can reserve the correct proportions during loading.

## 4. Responsive Images and Art Direction

The SVG uses one composition at all screen widths. Its meaning does not depend on changing the crop or showing different content on mobile.

Because the graphic is vector-based, separate `srcset` and `sizes` image candidates are not needed for this asset.

I also did not use a `picture` element because there is no separate mobile composition or alternative image format that would improve the explanation.

If I add photographs in the future, I would evaluate compressed WebP or AVIF images, responsive source sizes, and appropriate fallbacks.

## 5. Accessibility Decisions

The homepage SVG is informative, so its HTML image element includes meaningful alt text. It also includes a visible figure caption.

The SVG file itself includes a title and description for additional context when accessed directly.

The remaining HTML/CSS diagrams use descriptive ARIA labels and nearby written explanations.

There are no decorative image files requiring empty alt text.

The filenames `cat.jpg` and `dog.jpg` appear only inside educational HTML code examples. They are not actual image assets loaded by the website.

## 6. Audio, Video, Animation, and Embeds

The website does not currently contain audio, video, external media embeds, or animated media.

Captions, transcripts, media controls, and embed titles are therefore not applicable to the current content.

The existing CSS interaction transitions continue to respect the reduced-motion preference implemented in Module 3.

## 7. Font Sources and Licensing

The website uses system font stacks instead of downloadable web fonts.

Because no external font files are bundled or downloaded, there is no third-party web font asset to license, preload, or configure with `font-display`.

The fallback stacks allow the browser to choose an installed font when a preferred font is unavailable.

## 8. Optimization Summary

The main media optimization decisions were:

- Use one lightweight SVG for an informative homepage illustration.
- Keep existing diagrams as HTML/CSS instead of converting them into unnecessary raster images.
- Avoid additional image downloads where they do not improve the content.
- Reserve image dimensions to reduce layout-shift risk.
- Use informative text alternatives and visible explanations.
- Use system fonts to avoid extra font downloads.

Actual image file size, loading behavior, and layout stability will be recorded in the Module 4 testing document after browser testing.
