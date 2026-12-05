# GIT 414 - Final Capstone Technical Defense

**Project:** Beginner's Guide to Web Design

## 1. What I Built and Who It's For

For my capstone, I built a five-page educational website called Beginner's Guide to Web Design. It's designed for people who are completely new to web design and want to understand the basics without getting overwhelmed.

The website includes a homepage and four lessons covering HTML, CSS, responsive design, and accessibility. Each lesson has straightforward explanations, examples, and links to related topics.

I kept the same scope from my original planning package because I wanted to focus on making a smaller website work well instead of adding features that weren't necessary.

## 2. My Main Design and Technical Decisions

I built the website using HTML and CSS without relying on JavaScript or a backend.

One of my main decisions was organizing the CSS into six cascade layers. I also used design tokens and reusable classes so the five pages could share the same styling without repeating everything.

For responsive design, I used CSS Grid, intrinsic sizing, logical properties, and container queries. These allow the layout to adjust based on the available space rather than requiring a completely separate design for each screen size.

I also created an original SVG diagram for the homepage and used system fonts instead of downloading additional fonts. This kept the website lightweight while still making the content readable.

Accessibility was another priority. I used semantic HTML, skip links, visible keyboard focus styles, descriptive image alternatives, and reduced-motion support.

For discoverability, I added page-specific canonical URLs, Open Graph metadata, and JSON-LD structured data.

## 3. What I Tested

I tested the website throughout the semester and repeated several important checks before the final release.

All five pages passed HTML validation during Module 6. During the final release sprint, I validated HTML Basics and Responsive Design again, and both passed with zero errors and warnings.

I also tested ten navigation and content links on the published website, and all of them worked.

The homepage passed responsive testing at 320px, 768px, 1280px, and 200% browser zoom. I checked keyboard navigation, visible focus indicators, the skip link, and link activation.

I ran a Lighthouse Desktop Performance audit and received a score of 100/100. Earlier accessibility audits also gave all five pages scores of 100/100.

Finally, I inspected the published homepage metadata and checked its appearance and navigation in both Chrome and Safari.

## 4. Problems I Fixed

The biggest HTML corrections happened during Module 5. I discovered six diagram containers that were closing before their intended content. I corrected those elements and validated the affected pages again.

During Module 7, I also fixed three documentation inconsistencies involving outdated README paths, internal-link labels, and the planned social-preview image.

I didn't find any major new functional problems during the final release checks, so I avoided making unnecessary changes to the website.

## 5. Remaining Limitations

There are still a few limitations.

The W3C CSS validator reported four errors involving modern container-query syntax, even though the tested layouts worked in Chrome and Safari.

Lighthouse also identified a small cache-lifetime improvement opportunity, with an estimated saving of 5 KiB.

The homepage uses an SVG image for Open Graph metadata, which might not display as a social preview on every platform.

I also haven't completed a full screen-reader walkthrough or tested every page in every browser. Because of that, I wouldn't claim that the website has perfect accessibility or compatibility in every situation.

## 6. Final Reflection

I'm satisfied with how the project developed over the semester. I started with a planning package and wireframes, then gradually built and improved the same website through each module.

The biggest thing I learned was that building a website isn't just about making the pages look right. I also had to think about how the CSS is organized, how content responds to different screen sizes, whether people can navigate with a keyboard, and how to test and document the final result.

I think the finished website meets the goals I established in Module 1. It provides a simple introduction to web design and demonstrates the HTML, CSS, accessibility, and responsive design practices I learned in GIT 414.

## 7. AI Assistance Disclosure

I used AI assistance to help organize my technical explanations, clarify some coding concepts, and improve the wording of my documentation. I reviewed the suggestions, completed the browser testing myself, and made the final decisions about the project.