# GIT 414 - Final Capstone Release Report

**Project:** Beginner's Guide to Web Design  
**Course:** GIT 414   
**Release Testing Date:** December 4, 2026

**GitHub Repository:** https://github.com/rahilsingh2003/beginner-web-design

**Published Website:** https://rahilsingh2003.github.io/beginner-web-design/

## 1. Project Overview

For my final capstone, I completed a five-page educational website called Beginner's Guide to Web Design. The website is meant for people who are new to web design and want a simple introduction to HTML, CSS, responsive layouts, and accessibility.

The final website includes Home, HTML Basics, CSS Basics, Responsive Design, and Accessibility. Each page has its own learning content, examples, and navigation to related topics.

I kept the same five-page structure from my Module 1 planning package instead of adding unnecessary features. The website uses HTML and CSS without requiring JavaScript, a backend, or external frameworks.

## 2. Development and Design Decisions

Throughout the semester, I improved the same website in stages.

**Module 1 - Planning**

I created a planning package covering the website's purpose, audience, content organization, page requirements, responsive wireframes, and acceptance criteria. The final site follows that original scope.

**Module 2 - CSS Architecture**

I organized my stylesheet into six cascade layers: reset, base, layout, components, utilities, and overrides. I also used design tokens and reusable components to keep the styling consistent across the five pages.

**Module 3 - Responsive Layouts**

I improved the responsive system using intrinsic CSS Grid, flexible spacing, logical properties, and container queries. I also added reduced-motion support and documented fallback behavior.

**Module 4 - Media and Typography**

I created an original SVG illustration showing the basic structure of a webpage. I also improved typography using system font stacks, fluid sizing, readable line lengths, and responsive image styling.

**Module 5 - Accessibility**

I reviewed the website for accessibility issues, corrected six HTML diagram containers, validated all five pages, and completed automated and manual accessibility testing.

**Module 6 - Discoverability**

I added page-specific canonical URLs, homepage Open Graph metadata, and WebSite JSON-LD structured data. I also improved two internal link labels and documented the website's metadata decisions.

These changes helped me build on earlier work without having to redesign the website for every assignment.

## 3. Final HTML and CSS Validation

**Tools:** W3C Nu HTML Checker and W3C CSS Validation Service

During my Module 7 release sprint, I validated two representative pages using their published URLs.

- HTML Basics - 0 errors, 0 warnings, Pass
- Responsive Design - 0 errors, 0 warnings, Pass

I selected these pages because they contain educational diagrams and code examples, including the components I had corrected during Module 5.

The other three HTML pages previously passed validation during Module 6, but I did not repeat their validation during this final sprint.

I also checked the published stylesheet using the W3C CSS Validation Service. The validator reported four errors involving `container-type`, `container-name`, and `@container`.

These are modern CSS container-query features that I intentionally used in my responsive design. The validator did not recognize the syntax, but the tested layouts continued working in Chrome and Safari.

I decided to document these messages rather than remove useful CSS features just to satisfy the validator.

## 4. Navigation and Link Testing

**Tool:** Google Chrome

I tested the five main navigation links on the published homepage, along with five content links.

The navigation links included Home, HTML Basics, CSS Basics, Responsive Design, and Accessibility.

The content links included Start Learning HTML, Learn HTML, Learn CSS, Learn Responsive Design, and Learn Accessibility.

**Result:** All ten tested links opened their intended destinations.

I did not find any broken links during these checks, so no changes were necessary.

## 5. Responsive Layout and Browser Zoom

**Tools:** Chrome DevTools and browser zoom

I tested the published homepage at the following conditions:

- 320px viewport - Pass
- 768px viewport - Pass
- 1280px viewport - Pass
- 200% browser zoom - Pass

I checked the navigation, topic-card layouts, text readability, SVG scaling, and overall page reflow.

All four conditions passed without reported overlapping content, cut-off text, or unnecessary page-level horizontal scrolling.

Earlier testing from Modules 3 through 5 also covered other representative pages and responsive conditions.

## 6. Accessibility Testing

**Tools:** Google Chrome, keyboard navigation, Chrome DevTools, and Lighthouse

During Module 7, I repeated five keyboard checks on the published homepage.

- Skip link visibility and activation - Pass
- Header navigation and visible focus - Pass
- Main content links and focus - Pass
- Shift + Tab reverse navigation - Pass
- Enter activation and keyboard traps - Pass

All five checks passed.

I also carried forward the accessibility testing evidence from Module 5. During that module, all five HTML pages received Lighthouse Accessibility scores of 100/100.

That earlier audit also included responsive reflow, increased text spacing, color contrast, reduced-motion behavior, and an accessibility-tree sample.

Although the automated results were positive, I understand that a perfect Lighthouse score does not guarantee complete WCAG conformance. I did not complete a full screen-reader walkthrough or test every possible accessibility condition.

## 7. Performance Diagnostic

**Tool:** Chrome Lighthouse, Desktop Performance audit

I ran Lighthouse on the published homepage during Module 7.

**Performance Score: 100/100**

Recorded metrics:

- First Contentful Paint: 0.2 seconds
- Largest Contentful Paint: 0.2 seconds
- Total Blocking Time: 0 milliseconds
- Cumulative Layout Shift: 0
- Speed Index: 0.5 seconds
- Passed audits: 24

Lighthouse identified inefficient cache lifetimes as a possible improvement, with an estimated saving of 5 KiB.

Because this is a small static website hosted through GitHub Pages, I decided to document the finding rather than introduce additional hosting complexity for such a small potential improvement.

These numbers describe one specific Lighthouse test and should not be treated as guaranteed results for every visitor or device.

## 8. Published Metadata and Asset Verification

**Tool:** Chrome View Page Source

I inspected the published homepage source and confirmed that it contained:

- A descriptive HTML title and meta description.
- The homepage's preferred canonical URL.
- Five Open Graph metadata properties.
- WebSite JSON-LD structured data.
- The shared CSS stylesheet reference.
- The SVG illustration path used for the Open Graph image.

The homepage SVG also includes descriptive alternative text, explicit dimensions, and a visible caption.

The structured data had previously passed the Schema.org Validator during Module 6 with zero errors and zero warnings.

One limitation is that some social platforms might not support SVG images for sharing previews. A separate PNG could improve compatibility in the future, but I did not consider it necessary for the current educational website.

## 9. Browser Compatibility

I checked the published homepage in Google Chrome and Apple Safari.

In Safari, I reviewed the navigation, topic cards, SVG illustration, and responsive behavior after resizing the browser window.

The homepage appeared and worked consistently in both browsers under the conditions I checked.

I did not complete a full compatibility audit across every page or browser version, so my conclusions are limited to the tests performed.

## 10. Issues Fixed and Retesting

The most important website corrections happened during Module 5, when I fixed six prematurely closed HTML diagram containers across the HTML Basics and Responsive Design pages.

After those changes, the affected pages passed W3C validation, and their diagrams displayed correctly during visual testing.

During Module 7, I also addressed three documentation inconsistencies:

**Issue 1 - Outdated README paths**

I updated references to the responsive testing, asset inventory, and media/typography notes so they matched the actual filenames.

**Issue 2 - Outdated link labels**

I updated the Module 6 metadata inventory to reflect the descriptive links already implemented on the CSS Basics page.

**Issue 3 - Outdated social-preview plan**

I corrected the Module 6 inventory to describe the SVG image actually used in the Open Graph metadata instead of the earlier proposed PNG.

I reviewed these changes in VS Code, saved them, and successfully committed and synced the updates to GitHub.

These three issues involved documentation accuracy rather than broken website functionality. The website itself did not require new HTML or CSS fixes during the release sprint.

## 11. Known Limitations and Deferred Improvements

The website is ready for its intended course-project scope based on the checks I completed, but some limitations remain:

- The W3C CSS validator reports four errors involving modern container-query syntax.
- Lighthouse identified a minor cache-lifetime improvement opportunity.
- SVG social-preview support can vary between platforms.
- The final responsive and compatibility checks focused primarily on the homepage.
- A full screen-reader walkthrough and exhaustive cross-browser audit were not completed.
- Search indexing, rankings, and social-preview rendering were not independently established.

I also decided not to add JavaScript interactions, user accounts, a backend, or additional pages. Those features would increase the scope without improving the main learning tasks.

## 12. Final Release Decision

Based on my completed testing, I consider the website ready for submission as my GIT 414 capstone.

The five-page website matches my original planning package, uses an organized HTML/CSS structure, responds to different screen sizes, and includes accessibility and discoverability improvements.

The final release checks did not reveal any major functional problems. I documented the CSS validator messages, performance opportunity, browser-testing limits, and other known issues instead of making unsupported claims.

My main goal was to finish a complete, usable, and well-documented educational website rather than keep adding features near the deadline.

## 13. AI Assistance Disclosure

I used AI assistance to help organize my release documentation, interpret validator messages, and clarify some of my technical explanations. I completed the browser testing myself, reviewed the suggested changes, and based my conclusions on the results I actually observed.