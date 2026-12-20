# Baze Learning Lab accessibility remediation review
2026-12-19 ET. Candidate only; no deploy by reviewer.

Scope: app-directory homepage and its internal For Parents alignment page. Separate linked apps, external services and actual screen-reader hardware/software remain outside scope.

## Baseline defects
- WCAG 1.4.3: orange eyebrow text color contrast was 3.23:1.
- WCAG 2.5.3: brand visible text absent from programmatic name (axe mismatch on both pages).
- WCAG 2.4.1 / 2.4.11: skip link layered behind sticky header and failed to move focus to main.
- WCAG 2.1.1: no visible desktop nav or toggle at 601–650px.
- WCAG 1.4.10: 320px For Parents layout 324px wide.
- Search lacked reliable visible focus on the control (browser outline removed); changing result count not announced.
- Parent narrow table CSS changed display semantics; static roles now preserve row/column headers.
- Keyboard escape and target-size improvements; stronger form borders, darkened heading and card accent colors.

## Candidate deploy list and original GitHub blob SHA
`wcag-directory/candidate/index.html` 2d8f40a3985ea6d2aff3ce22602b3711420d565e
`wcag-directory/candidate/styles.css` 509f43b6f5e3c0d7d760c5121d81549daab7cfcd
`wcag-directory/candidate/script.js` 9dfb23767979b2d0df7b1de4f121ac7e1cd4d106
`wcag-directory/candidate/parents.html` 62562f285fa97b93e04bd9b038a79cd3befb3ecd
`wcag-directory/candidate/parents.css` 3d34e9a166965913bbdb7c16f894c4769869cafb
`wcag-directory/candidate/parents.js` d7558913a6e7c12723df42e6309cacc3d04d5e63

## Evidence
- original-audit.jsonl, candidate-audit.jsonl: axe with WCAG 2.0, 2.1 and 2.2 A/AA tags in real headless Chromium, both pages at 320px, 625px and 1280px. Six states, zero detected candidate violations.
- interactions-results.txt: 126 passing manual-style keyboard/behavior and layout assertions across six widths each page (320,400,625,768,1024,1280). 13 existing app cards retained; search and technology filter work; status live counter; For Parents filters; bypass navigation; Escape closes mobile navigation; text-spacing override and no document horizontal overflow.
- focus-results.jsonl: 285 sequential focus positions across index and parents at 320 and 1280; none with missing outline, outside viewport, or entirely behind sticky header. Search uses visible wrapper focus. Actual screen readers are not installed; browser accessibility tree is not a substitute.
- semantic-results.txt: all five parent page tables in browser AX tree at desktop and phone widths, 152 row headers, 55 column headers, 608 cells; preserves mobile data-cell semantics.
- RGBA contrast checks on all card accent/background pairs >=5.22:1; revised eyebrow >=5.60:1 on sampled stops, input borders vs white 3.83:1.

Limitations: Headless Chromium with Google fonts/network intentionally blocked; not physical iOS/Android devices, NVDA/Narrator/VoiceOver, or a human conformance review of all WCAG criteria. No claim of full conformance. Public statement on directory reflects limitations. Existing generation comment in For Parents page references a generator that was not available on GitHub; if regenerated from elsewhere, preserve these accessibility changes. No app or content links changed.
