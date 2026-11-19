# Module 3 - Responsive Testing Evidence

**Project:** Beginner's Guide to Web Design  
**Course:** GIT 414  
**Testing Date:** 11/19/2026  
**Browser:** Google Chrome Version 157  
**Testing Tools:** VS Code Live Server and Chrome DevTools

## 1. Responsive Layout Testing

### Test 1: Narrow Layout - 320px

**Pages Tested:** Home and HTML Basics

**What I Checked:**
- Navigation links fit within the screen.
- Topic cards stack vertically.
- Text remains readable.
- No page-level horizontal scrolling.
- Code examples can scroll inside their own containers.

**Observation:** At 320px, the navigation links wrapped to fit the smaller screen without going outside the page. The homepage topic cards stacked into a single column, and the text was still readable. On the HTML Basics page, the code examples stayed inside their containers and could scroll horizontally when needed. I didn't notice any page-level horizontal scrolling or overlapping content.

**Result:** Pass

### Test 2: Narrow Layout - 375px

**Page Tested:** Home

**What I Checked:**
- Navigation wraps when necessary.
- Topic cards display in a single column.
- Content fits the available width.

**Observation:** At 375px, the homepage adjusted to the available screen width. The navigation links wrapped onto additional lines, and all four topic cards remained stacked vertically. The introduction, diagram, and other content fit without causing horizontal scrolling.

**Result:** Pass

### Test 3: Medium Layout - 768px

**Pages Tested:** Home and HTML Basics

**What I Checked:**
- Topic cards reorganize into multiple columns when space allows.
- Example cards use the available width.
- Navigation remains readable.
- No content overlaps.

**Observation:** At 768px, the homepage topic cards started arranging themselves into multiple columns instead of staying in one long vertical stack. The example cards on the HTML Basics page also adjusted to use the extra space. The navigation remained readable, and I didn't notice any overlapping elements or layout problems.

**Result:** Pass

### Test 4: Wide Layout - 1280px

**Pages Tested:** Home and Responsive Design

**What I Checked:**
- The header and navigation have enough space.
- The homepage topic cards use multiple columns.
- Introductory text and diagrams appear side by side.
- The main content remains centered.

**Observation:** At 1280px, the website displayed the wider desktop layout correctly. The header and navigation had enough space, and the homepage topic cards appeared across multiple columns. The introductory text and diagrams were positioned side by side, while the main content stayed centered instead of stretching across the entire screen. The Responsive Design page also displayed its content and diagrams without any noticeable issues.

**Result:** Pass

### Test 5: Browser Zoom - 200%

**Page Tested:** HTML Basics

**What I Checked:**
- Text remains readable.
- Navigation can wrap without overlapping.
- Code examples remain accessible.
- Content reflows without being cut off.

**Observation:** When I increased Chrome's zoom to 200%, the HTML Basics page adjusted to the smaller available viewing area. The navigation wrapped as needed, and the text remained readable. The code examples stayed accessible within their containers, and I didn't notice content overlapping or getting cut off. The layout was still usable at the higher zoom level.

**Result:** Pass

## 2. Keyboard Navigation Testing

**Page Tested:** Home

**What I Checked:**
- Tab moves through interactive elements.
- Shift + Tab moves backward.
- Keyboard focus indicators are visible.
- The "Skip to main content" link works.

**Observation:** I tested the homepage using only my keyboard. Pressing Tab moved through the interactive links, while Shift + Tab let me move backward. The focused links had visible outlines, making it easy to tell where I was on the page. The "Skip to main content" link also appeared when focused and worked when I pressed Enter.

**Result:** Pass

## 3. Reduced-Motion Preference Testing

**Page Tested:** Home

**Testing Method:** Chrome DevTools Rendering panel

**What I Checked:**
- Emulated `prefers-reduced-motion: reduce`.
- Checked whether the CSS transitions were disabled.
- Confirmed the page remained usable.

**Observation:** I used Chrome DevTools to simulate a visitor who prefers reduced motion. When I enabled the reduced-motion setting, the CSS transitions were disabled as expected. The homepage still looked normal, and the navigation links, buttons, and topic cards remained usable. This confirmed that the preference query was working without affecting the main content.

**Result:** Pass

## 4. Container Query and Fallback Testing

**Component Tested:** Homepage topic cards

**What I Checked:**
- Cards remain readable in narrow containers.
- Card layouts adjust when their container has enough space.
- Topic links remain accessible.
- The default layout works without the container-query enhancement.

**Observation:** I checked how the homepage topic cards responded to different amounts of available space. In narrower containers, the cards stayed readable with their normal layout. When the container had enough room, the container query applied the internal Grid layout to help organize the card content and links. The topic links remained accessible, and the default card styling still worked without the container-query enhancement.

**Result:** Pass

## 5. Issues and Fixes

**Issues Found:**

I didn't notice any major layout or accessibility problems during the tests I completed. The website responded correctly at the different screen widths, and the zoom, keyboard navigation, reduced-motion, and container-query checks all passed.

**Changes Made:**

No additional CSS fixes were necessary after testing. The Module 3 improvements, including intrinsic Grid layouts, logical properties, flexible spacing, container queries, and reduced-motion support, behaved as expected in the conditions I tested.

## 6. Screenshot Evidence

Screenshots are saved in the `docs/screenshots` folder.

- `home-320.png` - Homepage at a 320px viewport width.
- `home-768.png` - Homepage at a 768px viewport width.
- `home-1280.png` - Homepage at a 1280px viewport width.
- `zoom-200.png` - HTML Basics page at 200% browser zoom.
- `keyboard-focus.png` - Visible keyboard focus indicator.
- `reduced-motion.png` - Reduced-motion preference test in Chrome DevTools.

These screenshots provide supporting evidence for the responsive layouts, accessibility checks, and user-preference testing.

## 7. Final Testing Summary

Overall, the Module 3 responsive layout improvements worked as expected during my testing in Chrome. I checked the website at 320px, 375px, 768px, and 1280px, and the layouts adjusted without causing any noticeable problems. The 200% zoom, keyboard navigation, reduced-motion preference, and container-query tests also passed.

I didn't find any issues that required additional CSS changes. The updated layouts follow the goals from my Module 1 Planning Package by keeping the website readable on smaller screens, using available space more effectively on larger screens, and maintaining accessibility. I also kept the existing CSS architecture from Module 2, so these improvements build on the same system rather than replacing it.