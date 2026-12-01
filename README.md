# Fenwick Falls Family Medicine: website concept

A website concept for a small, independent family medicine practice. It puts what patients look for first at the top of the page: the phone number, today's hours with an open or closed status, the address, and a way to request an appointment.

Fenwick Falls Family Medicine is a fictional practice used as a public portfolio piece. The providers, address, phone numbers and insurance list are made up.

**Live demo:** https://martialsystems.github.io/private-practice-demo/

## Results

Measured on the live demo on 30 November 2026 (America/Chicago) with Lighthouse 12.8, mobile preset, median of three runs per page. One of the nine runs scored 99 for performance on the home page because of a blocking-time blip. Every other score in every run was 100.

| Page | Performance | Accessibility | Best Practices | SEO | Median LCP | Transfer |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Home | 100 | 100 | 100 | 100 | 0.9 s | 12 KB |
| Request an appointment | 100 | 100 | 100 | 100 | 0.9 s | 8 KB |
| Patient portal and resources | 100 | 100 | 100 | 100 | 0.8 s | 7 KB |

![Lighthouse scores for the three live pages](docs/lighthouse.png)

## What's on the page

- Call, request an appointment, and an emergency note before any scrolling
- Today's hours with an open or closed status, worked out from the visitor's clock in the practice's time zone
- Services, providers, new patient steps, a sample insurance list, parking and access details, after-hours care and an FAQ
- A request form that checks its fields and confirms the request. In the demo it sends nothing. A live site would hand it to a HIPAA-compliant scheduling or portal provider.
- Portal, refill, billing and forms links that go to a page explaining where a real site would hand off to the practice's portal

## Tech

- Static HTML with inline CSS and system fonts, no framework and no tracking
- Line drawings and the map are hand-built SVG, with no photos
- WCAG AA contrast, a skip link, large tap targets, keyboard focus styles, and reduced motion when the visitor asks for it
- Sticky call and appointment bar on small screens

## License

Copyright (c) 2026 Martial Systems LLC. All rights reserved. See [LICENSE](LICENSE). Concept by Martial Web Studios.
