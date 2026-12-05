# Beginner's Guide to Web Design

A five-page educational website introducing beginners to HTML, CSS, responsive design, and web accessibility.

Built for GIT 414: Advanced Web Coding.

## Website Pages

- Home
- HTML Basics
- CSS Basics
- Responsive Design
- Accessibility

## Project Structure

- `index.html` - Homepage and learning topics.
- `html-basics.html` - HTML explanations and code examples.
- `css-basics.html` - CSS explanations and code examples.
- `responsive-design.html` - Responsive layout examples.
- `accessibility.html` - Web accessibility fundamentals.
- `css/styles.css` - Shared CSS architecture and responsive styles.
- `images/webpage-anatomy.svg` - Original optimized SVG diagram.
- `docs/` - Architecture notes, layout notes, testing evidence, and asset documentation.

## Development Progress

### Module 2 - CSS Architecture

Established cascade layers, design tokens, reusable components, accessible states, and print styles.

### Module 3 - Responsive Layout Systems

Added intrinsic Grid layouts, logical properties, flexible spacing, container queries, reduced-motion support, and responsive testing.

### Module 4 - Media and Typography Optimization

Improved the typography system, introduced an informative SVG image, refined diagram accessibility labels, and documented media optimization and loading decisions.

## Testing Documentation

See:

- docs/MODULE3_RESPONSIVE_TESTING.md
- docs/MODULE4_ASSET_INVENTORY.md
- docs/MODULE4_MEDIA_TYPOGRAPHY_NOTES.md
- docs/MODULE4_TESTING.md`

## How to Run

Open the project folder in VS Code.

Open `index.html` using Live Server and navigate between the five pages.

No JavaScript, backend, or additional installation is required.

## Project Links

**GitHub Repository:** https://github.com/rahilsingh2003/beginner-web-design

**Published Website:** https://rahilsingh2003.github.io/beginner-web-design/

### Module 5 - Accessibility Conformance and Inclusive Quality

Reviewed and corrected diagram markup, validated all five HTML pages, and completed automated and manual accessibility testing.

All five pages passed W3C HTML validation and scored 100/100 on Lighthouse Accessibility. Testing also covered keyboard navigation, responsive reflow, browser zoom, text spacing, color contrast, reduced motion, and accessibility-tree sampling.

See `docs/MODULE5_ACCESSIBILITY_REPORT.md` for the testing results, remediation log, conformance summary, and limitations.

### Module 6 - Discoverability and Structured Content

Reviewed page titles, descriptions, headings, internal links, and image context across the five-page website.

Added page-specific canonical URLs, homepage Open Graph metadata, and WebSite JSON-LD structured data. Improved two lesson links to make their destinations clearer.

All five updated HTML pages passed W3C validation with zero errors and warnings. The homepage structured data also passed the Schema.org Validator with zero errors and warnings.

See `docs/MODULE6_METADATA_INVENTORY.md` for the page inventory, canonical and sitemap decisions, testing results, and limitations.

### Module 7 - Final Production Release

Completed the final release checks, including HTML/CSS validation, navigation and content links, responsive layouts, keyboard accessibility, Lighthouse performance, published metadata, and Chrome/Safari compatibility.

The two HTML pages checked during the final sprint passed with zero errors or warnings. Lighthouse reported a Desktop Performance score of 100/100. Four CSS validator errors involving modern container-query syntax were documented as a known limitation.

The release also includes three documentation corrections, a final release report, and a written technical defense.

**Final Documentation:**
- `docs/MODULE7_FINAL_RELEASE_REPORT.md`
- `docs/MODULE7_TECHNICAL_DEFENSE.md`
- `docs/module1/` - Original planning package and responsive wireframes.

**Published Website:** https://rahilsingh2003.github.io/beginner-web-design/

**GitHub Repository:** https://github.com/rahilsingh2003/beginner-web-design
  