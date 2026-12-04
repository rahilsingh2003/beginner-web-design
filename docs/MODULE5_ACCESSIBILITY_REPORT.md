# Module 5 – Accessibility Conformance and Inclusive Quality Report

**Project:** Beginner's Guide to Web Design  
**Course:** GIT 414  
**Testing Date:** December 3, 2026  
**Repository:** https://github.com/rahilsingh2003/beginner-web-design  
**Published Website:** https://rahilsingh2003.github.io/beginner-web-design/

## 1. Project Overview and Testing Scope

For Module 5, I continued improving the five-page educational website I've been building throughout the semester. My main goal was to check how accessible the website actually is, fix any problems I found, and document the results.

I tested all five pages instead of only the required three:

| Page | Why I Included It |
|---|---|
| Home | Contains the main navigation, skip link, learning cards, and SVG diagram. |
| HTML Basics | Contains headings, instructional code examples, and an HTML/CSS diagram. |
| CSS Basics | Contains code examples, reusable cards, navigation, and lesson links. |
| Responsive Design | Contains several visual diagrams and responsive layouts that need to remain understandable at different screen sizes. |
| Accessibility | Explains accessible design practices and provides an opportunity to check whether the website follows the principles it teaches. |

I used Google Chrome, Chrome DevTools, Lighthouse, the W3C Nu HTML Checker, and the WebAIM Contrast Checker.

Not every test was repeated on every page. HTML validation, Lighthouse, and keyboard navigation covered all five pages. The more detailed responsive, zoom, and text-spacing checks focused on Home, HTML Basics, and Responsive Design because those pages include the main image, diagrams, and code examples.

## 2. Semantic HTML and Document Structure

I reviewed the website's HTML structure, including headings, page titles, navigation, landmarks, links, and accessible names.

Each page uses a descriptive `<title>`, an HTML language attribute, and semantic elements such as `<header>`, `<nav>`, `<main>`, and `<footer>`. The website also uses headings to organize lessons, native anchor elements for navigation, and `aria-current="page"` to identify the active page.

I found a markup problem involving prematurely closed diagram containers in HTML Basics and Responsive Design. I corrected six instances so the diagram content sits inside its intended container.

After making those corrections, I uploaded all five HTML files to the W3C Nu HTML Checker.

| Page | Validation Result |
|---|---|
| Home | No errors or warnings |
| HTML Basics | No errors or warnings |
| CSS Basics | No errors or warnings |
| Responsive Design | No errors or warnings |
| Accessibility | No errors or warnings |

All five pages passed HTML validation after the corrections.

## 3. Automated Accessibility Testing

I ran Lighthouse's Accessibility audit in Google Chrome using Desktop mode and the Navigation audit.

| Page | Accessibility Score |
|---|---:|
| Home | 100/100 |
| HTML Basics | 100/100 |
| CSS Basics | 100/100 |
| Responsive Design | 100/100 |
| Accessibility | 100/100 |

The audits were performed on December 4, 2026, using Chrome/Chromium 158 and Lighthouse 13.5.0.

All five pages received a score of 100. Lighthouse also listed additional manual checks involving keyboard navigation, focus order, accessibility roles, and other behaviors that automated tools cannot fully evaluate.

I understand that a perfect Lighthouse score doesn't mean a website is automatically fully accessible. I used these results alongside manual testing rather than treating the scores as proof of complete conformance.

## 4. Manual Keyboard and Focus Testing

I tested keyboard navigation on all five pages.

For each page, I used Tab and Shift + Tab to move through the links, checked that focused elements were visible, tested the skip link using Enter, and verified that navigation links opened their intended destinations.

I also checked whether the current page was visually identified in the navigation and whether I encountered any keyboard traps.

**Results:**

- The skip link appeared when I focused it.
- Pressing Enter on the skip link moved to the main content.
- Interactive links displayed visible focus indicators.
- Tab and Shift + Tab followed a logical order.
- Navigation links could be activated using Enter.
- The current page was visibly highlighted.
- I did not encounter keyboard traps during testing.

All five pages passed the manual keyboard checks I performed.

## 5. Responsive Reflow and Browser Zoom

I tested the Home, HTML Basics, and Responsive Design pages at three viewport widths using Chrome DevTools.

| Page | 320px | 768px | 1280px | 200% Zoom |
|---|---|---|---|---|
| Home | Pass | Pass | Pass | Pass |
| HTML Basics | Pass | Pass | Pass | Pass |
| Responsive Design | Pass | Pass | Pass | Pass |

At each size, I checked whether text remained readable, navigation stayed usable, and images or diagrams fit within their layouts.

I also checked that the entire page did not require unnecessary horizontal scrolling. Longer code examples were allowed to scroll inside their own containers.

All three pages passed the conditions I tested, and I did not observe content clipping or overlapping.

## 6. Increased Text Spacing

I used Chrome DevTools to temporarily apply increased text spacing without changing the website's actual CSS files.

The test applied:

- Line height of 1.5 times the font size.
- Letter spacing of 0.12em.
- Word spacing of 0.16em.
- Paragraph bottom spacing of 2em.

I tested Home, HTML Basics, and Responsive Design.

| Page | Result |
|---|---|
| Home | Pass |
| HTML Basics | Pass |
| Responsive Design | Pass |

The headings, paragraphs, links, learning cards, diagrams, and code examples remained usable in the conditions I checked. I didn't observe missing or overlapping text.

The temporary spacing rules were applied through DevTools and removed by reloading the pages.

## 7. Color Contrast and Focus Visibility

I checked several important text colors using Chrome DevTools and tested the focus outline color with WebAIM's Contrast Checker.

| Element | Contrast Ratio | Result |
|---|---:|---|
| Introductory paragraph text | 6.4:1 | WCAG AA Pass |
| Navigation link text | 7.41:1 | WCAG AA Pass |
| Primary button text | 7.41:1 | WCAG AA Pass |
| Focus outline against white | 6.08:1 | Pass against the tested background |

The paragraph text exceeded the WCAG AA requirement of 4.5:1 for normal text. The navigation and button text also exceeded that requirement.

The focus indicator uses `#A54500`. Against a white background, WebAIM reported a contrast ratio of 6.08:1, exceeding the 3:1 contrast threshold used for this check.

These results apply to the specific colors and backgrounds I inspected. I did not measure every possible hover, active, and background combination.

## 8. Images, Diagrams, Motion, and Complex Content

The homepage includes an original SVG illustration showing the header, main content, and footer of a webpage.

I checked that the image includes descriptive alternative text, has a visible figure caption, and remains readable at different sizes.

The HTML Basics and Responsive Design pages also contain diagrams made with HTML and CSS. These diagrams have descriptive ARIA labels and nearby explanations.

### Accessibility-Tree Sampling

I inspected the homepage SVG using Chrome DevTools' Accessibility panel.

Chrome reported:

- **Role:** image
- **Accessible name:** A description of the webpage's header, navigation, main content, and footer.
- **Name source:** HTML `alt` attribute.

This confirmed that Chrome exposes an image role and descriptive accessible name for that element.

I did not perform a full screen-reader test. The accessibility-tree sample only confirms what Chrome exposed for the inspected image, not how every screen reader would announce it.

### Reduced Motion

I tested the website's reduced-motion behavior using Chrome DevTools.

On the HTML Basics navigation link, the normal CSS transition duration was `0.18s`. After enabling `prefers-reduced-motion: reduce`, it changed to `0s`, and the transition property became `none`.

This confirmed that the tested navigation transition responds to the visitor's reduced-motion preference.

### Features Not Applicable

The current website does not include forms, data tables, audio, video, or embedded media.

Because those features are not present, form labels, validation errors, table headers and captions, audio/video transcripts, media controls, and embed titles were not applicable to this build.

I did not add unnecessary components just to create more accessibility tests.

## 9. Remediation Log

The main issue I found in the Module 4 files involved diagram containers being closed before their visible content. This occurred in six components across two pages.

These are six separate affected components, although they all share the same underlying markup mistake. I documented each instance to show where it occurred, what I changed, and how I checked the result.

### Finding 1 — HTML Page Structure Diagram

**Location:** `html-basics.html`  
**Priority:** Medium

**Issue and evidence:** The opening diagram element had a closing `</div>` immediately after its `aria-label`. Its visible heading, paragraph, and link examples were therefore outside the intended diagram container.

**Impact:** This created an incorrect relationship between the accessible diagram label and the visible diagram content.

**Fix:** Removed the premature closing tag and kept the correct closing tag after the diagram content.

**Retest:** I inspected the corrected page and confirmed that `html-basics.html` passed W3C HTML validation with no errors or warnings.

### Finding 2 — Narrow vs. Wide Layout Diagram

**Location:** `responsive-design.html`  
**Priority:** Medium

**Issue and evidence:** The diagram container was closed before the narrow and wide layout comparison.

**Impact:** The visual comparison was not properly contained within the element carrying its descriptive accessible name.

**Fix:** Removed the premature closing tag so the comparison belongs to the labeled diagram container.

**Retest:** The corrected diagram displayed normally, and the page passed W3C HTML validation.

### Finding 3 — Mobile Layout Diagram

**Location:** `responsive-design.html`  
**Priority:** Medium

**Issue and evidence:** The Mobile mini-grid container was closed before the A, B, and C blocks.

**Impact:** The labeled diagram element did not contain the visual blocks it was intended to describe.

**Fix:** Removed the premature closing tag and kept the closing tag after the three blocks.

**Retest:** The Mobile diagram displayed correctly, and the page passed HTML validation.

### Finding 4 — Tablet Layout Diagram

**Location:** `responsive-design.html`  
**Priority:** Medium

**Issue and evidence:** The Tablet mini-grid was prematurely closed before its visual blocks.

**Impact:** This separated the accessible diagram label from its intended content structure.

**Fix:** Corrected the opening container so the A, B, and C blocks remain inside it.

**Retest:** The Tablet diagram displayed normally, and the page passed HTML validation.

### Finding 5 — Desktop Layout Diagram

**Location:** `responsive-design.html`  
**Priority:** Medium

**Issue and evidence:** The Desktop mini-grid contained the same premature closing-tag problem.

**Impact:** The diagram's visual content was outside the labeled container.

**Fix:** Removed the extra closing tag and retained the proper closing tag after the blocks.

**Retest:** The Desktop diagram displayed correctly, and the page passed HTML validation.

### Finding 6 — Flexible Image Example

**Location:** `responsive-design.html`  
**Priority:** Medium

**Issue and evidence:** The Flexible Images diagram container was closed before its image-size comparison.

**Impact:** The descriptive diagram label was separated from the visible example it described.

**Fix:** Removed the premature closing tag so the image placeholders remain inside the intended diagram element.

**Retest:** The diagram displayed normally, and the page passed W3C HTML validation.

### Remediation Summary

All six affected diagram components were corrected and reviewed. Both edited HTML files passed validation with zero errors or warnings after the changes.

The responsive page also displayed normally during visual inspection. Later testing included Lighthouse, keyboard navigation, responsive reflow, and text-spacing checks.

I did not conduct screen-reader testing of the diagrams before and after the corrections, so I am not claiming a measured improvement in screen-reader behavior. The confirmed improvement is the corrected HTML structure and intended relationship between diagram labels and content.

## 10. Conformance Summary and Limitations

Overall, the website performed well during the accessibility checks I completed for Module 5.

All five pages passed HTML validation, received Lighthouse Accessibility scores of 100/100, and passed my manual keyboard navigation tests.

The three-page responsive sample also passed the screen-width, browser zoom, and increased text-spacing checks. The sampled text colors and focus outline met the contrast thresholds used in those tests.

The main code corrections involved six diagram containers in HTML Basics and Responsive Design. After fixing them, I confirmed that the affected pages passed HTML validation and that the diagrams displayed properly.

The homepage SVG also exposed an appropriate image role and accessible name in Chrome's accessibility inspection, and the tested reduced-motion setting successfully disabled the navigation transition.

There are still some limitations. I mainly tested in Chrome, did not complete a full screen-reader walkthrough, and did not test every possible device, browser, interaction state, or color combination. CSS Basics and Accessibility were not included in the detailed reflow and text-spacing sample.

Before a final public release, I would want to test the website with a screen reader, check it in another browser, and review any additional changes for accessibility regressions.

Based on my testing, the website appears to meet the accessibility expectations covered by the completed checks. However, I wouldn't claim complete WCAG conformance based only on Lighthouse scores and a limited manual audit.

## 11. AI Assistance Disclosure 

I used AI assistance to help organize my findings, clarify accessibility concepts, and improve my documentation. I performed the testing myself, verified the corrections, and based my conclusions on the results I observed.