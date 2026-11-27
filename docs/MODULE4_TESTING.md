# Module 4 - Media and Typography Testing Evidence

**Project:** Beginner's Guide to Web Design  
**Course:** GIT 414  
**Testing Date:** November 27, 2026  
**Browser:** Google Chrome  
**Testing Tools:** VS Code Live Server, Chrome DevTools, and macOS Finder

## 1. Responsive Layout and Media Testing

### Test 1: Narrow Layout - 320px

**Pages Tested:** Home and HTML Basics

**What I Checked:**
- The homepage SVG scales within the available screen width.
- Headings and paragraphs remain readable.
- The image caption fits without overflowing.
- Code examples stay inside their containers.

**Observation:** I tested the website at 320px using Chrome DevTools. The SVG adjusted to the narrow layout, and the updated typography remained readable. The navigation and content fit within the page, while longer code examples could scroll inside their own containers.

**Result:** Pass

### Test 2: Medium Layout - 768px

**Pages Tested:** Home and Responsive Design

**What I Checked:**
- The SVG maintains its proportions.
- Typography and spacing adjust properly.
- Responsive Grid layouts remain usable.
- Diagrams do not overlap the surrounding text.

**Observation:** At 768px, the homepage and Responsive Design page adjusted to the available space. The SVG maintained its proportions, and the text remained readable. The existing responsive Grid layouts continued working without overlapping content.

**Result:** Pass

### Test 3: Wide Layout - 1280px

**Pages Tested:** Home and HTML Basics

**What I Checked:**
- Homepage introduction and SVG display side by side.
- Main content remains centered.
- Typography maintains comfortable line lengths.
- SVG remains clear at a larger display size.

**Observation:** At 1280px, the homepage displayed the introduction and SVG diagram side by side. The text was readable, and the diagram remained sharp. The homepage topic cards displayed across four columns, and the overall layout stayed centered.

**Result:** Pass

## 2. Browser Zoom - 200%

**Pages Tested:** Home and HTML Basics

**What I Checked:**
- Text remains readable at 200% zoom.
- Navigation wraps without overlapping.
- The SVG and its caption remain accessible.
- Code examples remain usable.

**Observation:** I increased Chrome's browser zoom to 200% and checked the updated pages. The text remained readable, the navigation adjusted to the available space, and the SVG scaled without being cut off. Code examples also remained accessible within their containers.

**Result:** Pass

## 3. Slow-Network Loading

**Page Tested:** Home

**Testing Method:** Chrome DevTools Network panel

**Network Throttling:** Slow 4G  
**Cache:** Disabled

**What I Checked:**
- The SVG loads successfully.
- The browser reserves space for the image.
- No external font files are downloaded.
- The page remains usable while resources load.

**Recorded Network Results:**

| Resource | HTTP Status | Displayed Size |
|---|---|---|
| index.html | 200 | 5.8 KB |
| styles.css | 200 | 16.4 KB |
| webpage-anatomy.svg | 200 | 4.0 KB |

**Total Transferred:** 26.2 KB  
**Total Resources:** 25.3 KB  
**Network Finish:** Approximately 1.27 seconds

**Observation:** I tested the homepage using Slow 4G in Chrome DevTools with caching disabled. The HTML, CSS, and SVG loaded successfully with HTTP 200 responses. The webpage remained usable, and the diagram appeared correctly. I also checked the Network panel and did not see any downloadable web font requests.

**Result:** Pass

## 4. Media Dimensions and File Size

**Asset:** images/webpage-anatomy.svg

**Format:** SVG  
**Intrinsic Dimensions:** 960 x 600  
**Aspect Ratio:** 8:5  
**Actual File Size:** 2,252 bytes (approximately 2.2 KB)

**What I Checked:**
- The SVG loads without errors.
- It scales at different viewport widths.
- Its proportions remain consistent.
- The labels remain understandable.

**Observation:** I checked the SVG in macOS Finder and confirmed that the file is 2,252 bytes. I also verified that Chrome loads it successfully and displays the diagram correctly. The graphic remained clear at the different widths I tested.

**Result:** Pass

## 5. Accessibility Alternatives

**Pages Tested:** Home, HTML Basics, and Responsive Design

**What I Checked:**
- The homepage SVG has meaningful alt text.
- The SVG contains a title and description.
- The homepage figure includes a visible caption.
- Existing HTML/CSS diagrams have descriptive ARIA labels.
- No media requires missing captions or transcripts.

**Observation:** I inspected the image and diagram markup. The homepage SVG includes alternative text describing the header, main content, and footer. It also has a visible caption. The existing diagrams have descriptive labels explaining their purpose. Since the website does not contain audio, video, or embeds, additional captions and transcripts were not necessary.

**Result:** Pass

## 6. Layout Stability and Font Loading

**Page Tested:** Home

**What I Checked:**
- SVG dimensions are declared in HTML.
- Image proportions remain stable during loading.
- No unnecessary web font requests occur.
- System font fallbacks keep the text readable.

**Observation:** The homepage image uses explicit width and height attributes of 960 and 600, allowing the browser to reserve its aspect ratio. During my slow-network test, I did not notice unexpected content movement. The Network panel also showed no downloadable font requests, which matches the system-font strategy used in the CSS.

I did not record a numerical Cumulative Layout Shift (CLS) score, so this result is based on visual inspection rather than a measured CLS score.

**Result:** Pass (visual inspection)

## 7. Issues and Fixes

**Issues Found:** I did not notice any major media, typography, responsive layout, or accessibility problems during the completed checks.

**Changes Made:** No additional CSS fixes were necessary after testing. The SVG, fluid typography, and existing responsive layouts behaved as intended.

## 8. Screenshot Evidence

Supporting screenshots are stored in `docs/screenshots/`.

- `module4-home-320.png` - Homepage at a narrow viewport.
- `module4-home-1280.png` - Homepage at a wide viewport.
- `module4-zoom-200.png` - Browser zoom and text reflow.
- `module4-network.png` - Slow 4G loading and asset requests.
- `module4-svg-inspection.png` - SVG file size and asset inspection.

## 9. Final Summary

Overall, my Module 4 improvements worked as expected during testing. I checked the website at 320px, 768px, and 1280px, along with 200% browser zoom. The SVG scaled correctly, and the updated typography remained readable.

I also tested the homepage under Slow 4G network conditions. The HTML, CSS, and SVG loaded successfully, and there were no additional downloadable font requests.

The SVG is only 2,252 bytes, making it a lightweight choice for the homepage diagram. Its dimensions are declared in HTML to help reduce layout-shift risk.

These improvements build on the responsive layouts and CSS architecture from Modules 2 and 3 while keeping the website simple and accessible for beginners.
