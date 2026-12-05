# Module 6: Metadata Inventory and Snippet Plan

**Course:** GIT 414  
**Project:** Beginner's Guide to Web Design

## 1. Page List and Primary User Tasks

My capstone is a five-page educational website introducing beginners to HTML, CSS, responsive design, and accessibility.

**Home (`index.html`)**  
Introduces the website and helps visitors choose a topic to start learning.

**HTML Basics (`html-basics.html`)**  
Explains HTML structure, common elements, and basic code examples.

**CSS Basics (`css-basics.html`)**  
Explains how CSS controls colors, fonts, spacing, and page layouts.

**Responsive Design (`responsive-design.html`)**  
Introduces how websites adapt to different screen sizes.

**Accessibility (`accessibility.html`)**  
Explains introductory accessibility practices, including headings, alt text, keyboard navigation, and readable colors.

## 2. Page Titles and Meta Descriptions

Each page needs a unique title and a description that accurately reflects its content.

### Home

**Title:** Home | Beginner's Guide to Web Design

**Meta description:** A beginner's guide to learning HTML, CSS, responsive design, and accessibility.

### HTML Basics

**Title:** HTML Basics | Beginner's Guide to Web Design

**Meta description:** Learn the basics of HTML, including headings, paragraphs, links, and images.

### CSS Basics

**Title:** CSS Basics | Beginner's Guide to Web Design

**Meta description:** Learn the basics of CSS, including colors, fonts, spacing, and page layouts.

### Responsive Design

**Title:** Responsive Design | Beginner's Guide to Web Design

**Meta description:** Learn how responsive websites adjust to different screen sizes using CSS.

### Accessibility

**Title:** Accessibility | Beginner's Guide to Web Design

**Meta description:** Learn the basics of web accessibility, including headings, alt text, keyboard navigation, and readable colors.

These descriptions are based on the existing content of my website. I'll verify that they still match the current pages before completing the Module 6 deliverable.


### Canonical Decisions and Primary User Tasks

| Page | Primary Heading (H1) | Primary User Task | Preferred Canonical URL |
|---|---|---|---|
| Home | Welcome to Beginner's Guide to Web Design | Choose a topic and begin learning web design fundamentals. | https://rahilsingh2003.github.io/beginner-web-design/ |
| HTML Basics | HTML Basics | Understand HTML structure and explore common HTML elements. | https://rahilsingh2003.github.io/beginner-web-design/html-basics.html |
| CSS Basics | CSS Basics | Learn how CSS controls colors, typography, spacing, and layouts. | https://rahilsingh2003.github.io/beginner-web-design/css-basics.html |
| Responsive Design | Responsive Design | Understand how websites adjust to different screen sizes. | https://rahilsingh2003.github.io/beginner-web-design/responsive-design.html |
| Accessibility | Accessibility | Learn introductory accessibility practices and try keyboard navigation. | https://rahilsingh2003.github.io/beginner-web-design/accessibility.html |

I chose the published HTTPS GitHub Pages URLs as the preferred canonical addresses. Each lesson points to its own page because the lessons contain different educational content.

For the homepage, I chose the directory URL ending in `/` instead of `/index.html` to establish one preferred address.

These are my planned canonical decisions. I'll add the corresponding tags to the HTML files and verify them during Module 6 testing. Canonical tags provide a preference signal to search engines, but they don't guarantee which URL will be selected.


## 3. Headings and Internal Links

Each page has a main heading and internal navigation links that help visitors find related information.

**Home**

- Main heading: Welcome to Beginner's Guide to Web Design
- Internal link 1: Learn HTML - `html-basics.html`
- Internal link 2: Learn CSS - `css-basics.html`

**HTML Basics**

- Main heading: HTML Basics
- Internal link 1: Learn CSS - `css-basics.html`
- Internal link 2: Learn Responsive Design - `responsive-design.html`

**CSS Basics**

- Main heading: CSS Basics
- Internal link 1: Learn Responsive Design - `responsive-design.html`
- Internal link 2: Learn Accessibility - `accessibility.html`

**Responsive Design**

- Main heading: Responsive Design
- Internal link 1: Learn HTML - `html-basics.html`
- Internal link 2: Learn CSS - `css-basics.html`

**Accessibility**

- Main heading: Accessibility
- Internal link 1: Back to Home - `index.html`
- Internal link 2: HTML Basics (main navigation) - `html-basics.html`

The website uses regular HTML anchor links with `href` destinations instead of relying on JavaScript navigation. I'll review the links to make sure their labels are clear and their destinations work correctly.

## 4. Image Context and Accessibility

### Main Homepage Image

**Filename:** `images/webpage-anatomy.svg`

**Location:** Home page

**Purpose:** Illustrates three basic parts of a webpage: the header and navigation, main content, and footer.

**Alt text decision:** Keep descriptive alternative text explaining what the diagram represents rather than using a generic description like "web design image."

**Nearby context:** The homepage introduces web design fundamentals, and the diagram has a visible caption explaining its purpose.

The SVG was created during Module 4. It scales across screen sizes and includes dimensions to help prevent unexpected layout movement.

### Additional Educational Diagrams

The HTML Basics and Responsive Design pages also contain instructional diagrams created using HTML and CSS. Because these are part of the page markup, they don't have separate image filenames.

They illustrate HTML structure, narrow and wide layouts, different column arrangements, and flexible image sizing.

These diagrams have accessible descriptions and nearby explanations that connect them to the lesson content.

## 5. Social Preview Plan

I plan to make the homepage the primary shareable page because it introduces the complete website.

**Shareable page:** Home

**Open Graph title:** Beginner's Guide to Web Design

**Open Graph description:** Learn the basics of HTML, CSS, responsive design, and accessibility through beginner-friendly explanations and examples.

**Open Graph URL:** https://rahilsingh2003.github.io/beginner-web-design/

**Open Graph type:** `website`

**Open Graph image:** The original `images/webpage-anatomy.svg` illustration.

I decided to reuse the existing SVG instead of creating a separate PNG. The image is relevant to the homepage and already works as an educational illustration. However, some social platforms may not support SVG previews, so a PNG could be considered in the future if broader compatibility becomes necessary.

I'll also check that the metadata accurately represents the homepage and that any image URL is publicly accessible.

## 6. Validation Plan

For the Module 6 deliverable, I plan to complete the following checks.

**1. Titles and descriptions**  
Inspect all five HTML pages to confirm that their titles are unique and their descriptions match the visible content.

**2. Headings and internal links**  
Review heading structure and check that navigation links use valid destinations and understandable labels.

**3. Canonical URLs**  
Check that each page identifies its correct preferred GitHub Pages URL rather than pointing every page to the homepage.

**4. Robots directives**  
Verify that the public pages do not accidentally contain a `noindex` directive.

**5. Social metadata**  
Inspect the homepage's Open Graph title, description, URL, and image reference after implementation.

**6. Structured data**  
Add appropriate website-level JSON-LD structured data and check its syntax and properties using a suitable validator.

**7. Image context**  
Check that the homepage SVG has appropriate alternative text, a meaningful caption, and relevant surrounding content.

**8. Published website**  
After updating GitHub Pages, open the published pages to verify that the metadata and any linked assets are accessible.

I'll also review whether an XML sitemap is needed for the final deliverable.


## 7. Canonical, Robots, Sitemap, and SEO Decisions

### Canonical URLs

I added a canonical link to each of my five HTML pages using its preferred published GitHub Pages URL.

Each lesson has its own canonical URL because the pages cover different topics. For the homepage, I chose the URL ending in `/` instead of `/index.html`.

Canonical links help communicate my preferred URLs, but search engines can still choose a different canonical version.

### Robots Directives

My website is a public educational resource, so I don't want to prevent search engines from indexing its pages.

I did not add a `noindex` directive or create a restrictive `robots.txt` file. The five pages are intended to remain publicly accessible.

I'll inspect the published HTML to confirm that no unintended `noindex` directives are present.

### XML Sitemap

I decided not to create an XML sitemap for this module.

My website currently has only five pages, and all five are accessible through the main navigation. Search engines can discover these pages by following ordinary HTML links.

Google Search Central explains that small, well-linked websites may not need a sitemap. If my website grows significantly or becomes harder to navigate, I can reconsider adding one.

A sitemap can support discovery, but it does not guarantee indexing.

### SEO Claims I Will Not Make

**Claim 1: Adding metadata guarantees higher Google rankings.**

I cannot support this claim. Titles and descriptions help communicate page content, but they do not guarantee a particular ranking or search-result snippet.

**Claim 2: Canonical tags and sitemaps guarantee indexing.**

These features communicate preferred URLs and help with discovery. Search engines still make their own crawling, indexing, and canonicalization decisions.

**Claim 3: Valid structured data guarantees rich results.**

My JSON-LD can help search engines understand the website, but passing a validator does not guarantee that Google will display a special search feature.

### Sources

- Google Search Central — Canonical URLs:
  https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls

- Google Search Central — Introduction to robots.txt:
  https://developers.google.com/search/docs/crawling-indexing/robots/intro

- Google Search Central — Sitemaps Overview:
  https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview

- Google Search Central — Introduction to Structured Data:
  https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data


## 8. Final Thoughts

For Module 6, my goal is to improve how search engines and social platforms understand my website without changing its original educational purpose.

The website already includes page-specific titles, meta descriptions, semantic headings, internal links, and an accessible SVG illustration. I'll build on those existing features by checking canonical URLs, planning social-sharing metadata, and adding appropriate structured data.

I understand that these improvements support discoverability, but they don't guarantee search rankings, indexing, or rich results.


## 9. Module 6 Validation Results

### HTML Validation

I used the W3C Nu HTML Checker to validate all five updated HTML files after adding the canonical URLs, homepage Open Graph metadata, and structured data, and improving the two generic links on the CSS Basics page.

| Page | Errors | Warnings | Result |
|---|---:|---:|---|
| Home | 0 | 0 | Pass |
| HTML Basics | 0 | 0 | Pass |
| CSS Basics | 0 | 0 | Pass |
| Responsive Design | 0 | 0 | Pass |
| Accessibility | 0 | 0 | Pass |

All five pages returned the message: "Document checking completed. No errors or warnings to show."

The homepage validation screenshot is saved as `docs/screenshots/module6-html-validation.png`.

### Structured Data Validation

I tested the updated `index.html` source using the Schema.org Validator.

The validator recognized one `WebSite` item containing the website name, published URL, and description.

- Errors: 0
- Warnings: 0
- Result: Pass

Screenshot: `docs/screenshots/module6-structured-data.png`

### Metadata and Content Review

The website has unique titles and meta descriptions for all five pages. I added a page-specific canonical URL to each HTML document.

I also added Open Graph metadata and JSON-LD to the homepage. On the CSS Basics page, I changed two generic "Learn More" links to "Learn Responsive Design" and "Learn Accessibility."

The homepage's original `webpage-anatomy.svg` has a descriptive filename, meaningful alternative text, explicit dimensions, a visible caption, and surrounding educational context.

### Validation Limitations

Passing HTML validation does not guarantee search indexing, rankings, or accessibility conformance.

The Schema.org Validator confirmed that the structured data was recognized without reported errors or warnings. It does not guarantee rich search results.

The Open Graph image currently references an SVG. Some social platforms may not generate an image preview from this format.

The published GitHub Pages version still needs to be checked after the Module 6 changes are pushed.

## 10. AI Assistance Disclosure

I used AI assistance to help brainstorm wording alternatives, organize my metadata inventory, and clarify parts of the documentation. I reviewed the suggestions against my website's actual content, verified the implementation through testing, and avoided making unsupported claims about search rankings or indexing.