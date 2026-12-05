# Module 4 - Media and Typography Optimization Notes

**Project:** Beginner's Guide to Web Design  
**Course:** GIT 414

## 1. Building on Module 3

For Module 4, I continued improving the same five-page website rather than rebuilding it.

I kept my existing CSS architecture, responsive Grid layouts, container queries, and accessibility features. My main focus was improving media handling, typography, and layout stability.

## 2. Image Format and Optimization

I added an original SVG diagram to the homepage to explain the basic parts of a webpage.

SVG made sense for this illustration because it uses simple shapes and text. A vector image can scale across screen widths without needing several separate raster versions.

The SVG is stored locally in the project rather than loaded from an external service.

I also kept the existing HTML/CSS diagrams because they are already lightweight and useful for explaining different layouts.

## 3. Responsive Image Delivery and Art Direction

The new SVG uses an HTML image element with width and height attributes.

Its CSS uses `inline-size: 100%` and `block-size: auto` so it fits the available space while keeping its proportions.

I did not use `srcset`, `sizes`, or `picture` for the SVG because the same vector graphic works across the website's responsive layouts. Separate raster resolutions or different crops would not improve this particular diagram.

If the website includes photographs later, those features would be more relevant.

## 4. Media Accessibility

The SVG has alternative text explaining the header, main content, and footer.

I also added a figure caption so the explanation is available as regular page text.

The SVG contains a title and description, and I improved the ARIA labels on existing HTML/CSS diagrams.

I kept the explanations focused on what the visuals teach instead of only describing their appearance.

There are currently no audio files, videos, or embedded media requiring transcripts, captions, playback controls, or embed fallbacks.

## 5. Typography System

I expanded the existing CSS typography system using custom properties.

The main improvements include:

- A system font stack for body text and headings.
- A separate monospace font stack for code examples.
- Fluid font sizes using `clamp()`.
- Consistent heading line heights.
- A reading measure of approximately 68 characters.
- Improved code example line spacing.

I kept the typography fairly simple because the website is meant for beginners who are reading instructional material.

## 6. Font Loading and Fallbacks

I chose not to add downloadable web fonts.

System fonts are already available on the visitor's device, so the browser does not need to fetch a separate font file before displaying the text.

This avoids an unnecessary download and reduces the chance of text reflow caused by switching from a fallback font to a downloaded font.

The font stacks include several alternatives, so the exact font can vary depending on the visitor's operating system.

There are no bundled web fonts requiring additional licensing or a `font-display` strategy.

## 7. Layout Stability

The SVG image has explicit width and height attributes matching its intrinsic proportions.

The CSS allows the image to shrink responsively without changing that ratio.

This helps reserve space for the media and reduces the risk of content moving unexpectedly during loading.

The website also avoids large background images and downloadable fonts that could add unnecessary loading work.

## 8. Connection to the Capstone

These improvements support the goals established in my original planning package.

The website remains beginner-friendly, readable, responsive, and accessible.

The SVG supports the homepage introduction, while the typography changes improve the educational content throughout all five pages.

I kept the existing responsive layout system intact so the Module 4 work continues building on Modules 2 and 3.

## 9. Testing and Evidence

I will verify the final behavior using Chrome DevTools.

The tests cover narrow, medium, and wide layouts, 200% zoom, slow-network loading, image dimensions, accessibility labels, font requests, and layout-shift risk.

The recorded observations and screenshot references are kept in `MODULE4_TESTING.md`.
