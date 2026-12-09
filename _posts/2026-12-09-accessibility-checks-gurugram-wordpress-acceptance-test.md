---
layout: post
title: "Accessibility checks to require in a Gurugram WordPress acceptance test"
author: Lokendra Singh
date: 2026-12-09 10:00:00 +0530
description: "Accessibility checks to add to a Gurugram WordPress acceptance test: keyboard navigation, visible focus, headings, alt text, contrast, forms, media and WordPress-specific items."
---

By Lokendra Singh, Founder at Aukark

An acceptance test is the moment you, as the client, confirm that a new WordPress site does what was agreed before you pay the final instalment and take it live. Most acceptance tests in Gurugram focus on the visible things: does the homepage match the design, do the forms send, does it look right on a phone. Accessibility is usually missing from the list, and it is far cheaper to catch at acceptance than after launch.

Accessibility means people can use your site whether they navigate by keyboard, use a screen reader, have low vision, or are simply holding a phone in bright sunlight. The checks below do not need special training. Most can be done with a laptop, a phone and some patience.

## What the acceptance test is for

The acceptance test is not a design review. Design was approved earlier. Here you are checking the built site against the scope. If accessibility was mentioned in your scope, even in one line, these checks give that line teeth. If it was not, add it before the build starts on your next project, and still run the checks now so you know what needs fixing.

## Keyboard-only navigation

Put the mouse aside. Using only the Tab key, Shift+Tab and Enter, try to:

- Reach every menu item, including dropdowns.
- Open and close the mobile menu.
- Fill in and submit each form.
- Close any pop-up or cookie banner.

If you get stuck anywhere, or focus disappears into a hidden element, that is a failure to log.

## Visible focus and a skip link

While tabbing, you should always be able to see where you are: an outline or highlight around the current link or button. Many themes remove this outline for looks. Ask for it to be restored or restyled, not deleted. A "skip to content" link at the top, visible when focused, saves keyboard users from tabbing through the whole menu on every page.

## Headings that form a real outline

Each page should have one main heading, with section headings below it in a logical order. In WordPress, headings are often chosen for their size rather than their meaning, which produces a jumbled outline for screen reader users. A browser extension that lists headings makes this quick to check. The outline should read like a table of contents for the page.

## Alt text that describes, not decorates

Open the Media Library and look at the alt text field for the images used on key pages. Meaningful images, such as a photo of your office or a diagram, need a short description. Purely decorative images should have empty alt text so screen readers skip them. File names like "IMG-final-new" are not alt text.

## Colour contrast and text size

Light grey text on white looks elegant in a mock-up and is hard to read on a phone outdoors. Use a free contrast checker on body text, buttons and text placed over images. Also zoom the browser well beyond normal size and confirm text reflows without overlapping or forcing sideways scrolling.

## Forms with labels and clear errors

Every field needs a visible label, not just placeholder text that vanishes once you type. Submit a form with mistakes on purpose. The error message should say which field is wrong and why, in text, not only by turning a border red. Check that the confirmation message after a successful submission is announced clearly too.

## Media, motion and pop-ups

Videos should have captions if they contain speech. Autoplaying sliders should have a pause control. Pop-ups should be closable by keyboard and should not appear before the visitor has had a chance to read anything.

## WordPress-specific items

- Confirm the theme and page builder output proper buttons and links rather than clickable boxes.
- Check plugins that add sliders, tabs or accordions, since these are frequent problem areas.
- Make sure the editors you will use keep alt text and heading fields available, so new content stays accessible after handover.

## Writing it into the sign-off

Log each issue with the page, the step to reproduce it and a screenshot. Agree which items must be fixed before launch and which can follow in an agreed list. Keep the log with your handover documents, so whoever maintains the site later knows what was checked.

## Where this fits in our process

At [Aukark](https://aukark.com) these checks sit alongside forms, speed and mobile layout in the acceptance list we share with clients before launch. If you are planning a build and want to see how we scope it, [Aukark's WordPress page](https://aukark.com/wordpress-website-development-gurgaon) outlines the approach. We have worked on 250+ projects since 14 November 2020 with a team of 15, and our office is easy to find via [Aukark on Google Maps](https://www.google.com/maps?cid=7290571004573913677).

An accessible site is not a separate project. It is a few extra lines on a test you were going to run anyway.

Aukark  
Ground Floor, 10, Poorvi Marg, DLF Phase 2, Sector 25, Gurugram, Haryana 122002  
aukark.com  
+91 94522 09150
