# Module 3 - Responsive Layout Notes

**Project:** Beginner's Guide to Web Design  
**Course:** GIT 414

## 1. Building on Module 2

For Module 3, I continued working on the same five-page website from my Module 2 CSS Architecture Package. I kept my existing HTML pages, design tokens, reusable components, and six cascade layers. Instead of rebuilding everything, I added responsive improvements to the existing stylesheet.

## 2. Flexible Layout Foundation

I updated the main container using `inline-size`, `margin-inline`, and `min()` so the page can fit smaller screens while staying centered on wider screens. I also used `clamp()` for flexible section spacing and changed some physical spacing properties to logical properties.

These changes help the layout respond to available space without requiring separate spacing values for every device size.

## 3. Intrinsic Grid Layouts

I improved two main Grid patterns:

- **Homepage topic grid:** Uses `repeat(auto-fit, minmax(min(16rem, 100%), 1fr))` so the four learning cards can automatically rearrange based on available width.
- **Lesson example grid:** Uses `repeat(auto-fit, minmax(min(19rem, 100%), 1fr))` so HTML, CSS, and accessibility examples can form multiple columns when there is room.

I also applied similar flexible Grid patterns to the device comparisons and related-learning links.

## 4. Container Query Component

I added a container query for the reusable topic cards. When their surrounding card region is at least `40rem` wide, the cards use an internal Grid layout with three rows. This helps position their links consistently beneath the descriptions.

On narrower containers, the cards keep their simpler default layout. This behavior depends on the space available to the card region rather than only the browser window.

## 5. Breakpoints and Subgrid Decision

The main new media-query breakpoint is `70rem`. I chose it because the website has a long title, five navigation links, and content sections containing both explanations and diagrams or code examples. These elements need enough room before they can comfortably appear side by side.

Most card layouts now use intrinsic Grid sizing instead of needing additional viewport breakpoints. The earlier Module 2 breakpoint rules remain as simpler fallback layouts.

I did not add subgrid because the cards currently have a simple heading, paragraph, and link structure. Using regular Grid rows inside the cards is enough for this stage of the website. I can reconsider subgrid if the card content becomes more complicated.

## 6. User Preferences and Fallbacks

I included a `prefers-reduced-motion: reduce` media query that removes the new hover transitions when a visitor requests reduced motion.

I also wrapped the container-query enhancement in an `@supports` feature query. If container queries are unavailable, the cards retain their original readable layout.

## 7. Connection to My Planning Package

These changes follow the direction of my Module 1 planning package and wireframes: readable mobile content, flexible layouts for medium widths, a centered desktop container, reusable topic cards, and code examples that scroll inside their own boxes when needed.

I will document the actual browser results and screenshots separately in `RESPONSIVE_TESTING.md`.

## 8. AI Assistance Disclosure

I used AI to help explain CSS syntax, suggest possible edge cases, and troubleshoot issues while working on my responsive layouts. I reviewed the suggestions, made the final decisions about my code, and verified the website's behavior myself through browser testing.