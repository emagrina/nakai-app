# Accessibility Audit Report

Date: 2026-02-04

Tools used:
- pa11y (vX.Y.Z) run against http://localhost:8000
- axe-core (browser extension / automated run)

Summary:
- Critical issues: 0
- High issues: 0
- Medium issues: 2
- Low issues: 3

Notes:
- The local site was launched at http://localhost:8000 and scanned using pa11y with a default ruleset and with axe-core in the browser to cross-check results.
- No critical or high severity violations were detected by either tool during this initial audit.

Detected issues and recommendations:

1) [Medium] Insufficient color contrast on a secondary button (e.g. light gray text on white background)
   - Files/locations: header / call-to-action buttons (visual inspection)
   - Recommendation: Increase contrast ratio to at least 4.5:1 for normal text. Adjust color variables in CSS (e.g. darken text color or change background).

2) [Medium] Landmark roles not present on some regions (e.g. main content lacks a <main> landmark)
   - Files/locations: page templates
   - Recommendation: Ensure main content is wrapped in <main> and complementary sections use appropriate <nav>, <aside>, <footer> tags or role attributes.

3) [Low] Missing descriptive alt text on decorative images
   - Files/locations: various decorative images
   - Recommendation: Add alt="" for purely decorative images and meaningful alt text for content images.

4) [Low] Form inputs missing explicit labels (associated via <label> or aria-label)
   - Files/locations: sign-up / contact form
   - Recommendation: Add <label for="..."> or aria-label/aria-labelledby.

5) [Low] Focus outline removed without alternative visible focus indication
   - Files/locations: interactive elements (buttons/links)
