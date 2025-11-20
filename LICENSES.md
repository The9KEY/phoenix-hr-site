# Licensing Overview

This register catalogues Phoenix HR proprietary work alongside third-party assets. Maintain it as the authoritative reference whenever libraries, fonts, icon packs, or services are introduced.

## 1. Phoenix HR Proprietary Assets
- Website copy, layouts, custom illustrations, motion code, and bespoke SVGs.
- Copyright © 2025 Phoenix HR. All rights reserved.

## 2. Third-Party Assets

| Asset | Source | License | Notes |
| --- | --- | --- | --- |
| Inter font | Google Fonts | [SIL Open Font License 1.1](https://scripts.sil.org/OFL) | Used for body text. OFL requires no attribution but encourages including the license in distribution. |
| Figtree font | Google Fonts | [SIL Open Font License 1.1](https://scripts.sil.org/OFL) | Used for UI accents. Same OFL terms apply. |
| Material Symbols (planned UI icons) | Google Fonts | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) | Include Apache 2.0 text if SVGs/font files ship in the repo. |
| Lucide / Feather icon sets (planned) | https://lucide.dev / https://feathericons.com | [MIT License](https://opensource.org/licenses/MIT) | Keep MIT copyright + permission notice. |
| Heroicons / Tabler / Remix Icon (planned) | https://heroicons.com / https://tabler-icons.io / https://remixicon.com | MIT License | Same MIT terms; mention source in this table if adopted. |
| Phosphor Icons (planned) | https://phosphoricons.com | [MIT License](https://opensource.org/licenses/MIT) | Multi-weight icon family; retain MIT notice if redistributed. |
| Iconoir (planned) | https://iconoir.com | [MIT License](https://opensource.org/licenses/MIT) | Add license text if bundling SVG source. |
| Bootstrap Icons (planned) | https://icons.getbootstrap.com | [MIT License](https://opensource.org/licenses/MIT) | Requires MIT attribution when redistributing source files. |
| Carbon Icons (planned) | https://carbondesignsystem.com/guidelines/icons/library/ | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) | Include Apache 2.0 text if icons are shipped locally. |
| Simple Icons (planned) | https://simpleicons.org | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) | Brand marks released to the public domain; cite source in credits section. |
| Eva Icons (planned) | https://akveo.github.io/eva-icons | [MIT License](https://opensource.org/licenses/MIT) | Include MIT notice alongside SVG assets. |
| CSS.gg (planned) | https://css.gg | [MIT License](https://opensource.org/licenses/MIT) | Icons implemented via CSS + SVG; keep MIT license in distribution. |
| Stock imagery (Unsplash/Pexels/Adobe Stock) | Per provider | See provider’s terms | Log each image with its URL + license (e.g., Unsplash free use w/o attribution; Adobe Stock needs proof of purchase). |
| Video/loop assets (Envato/Storyblocks/etc.) | Per provider | Royalty-free with proof | Store receipts/export IDs; respect seat limits. |
| External JS SDKs (e.g., Calendly, Typeform, Google Maps) | Per provider | SaaS Terms of Service | Add entries here when embeds/scripts are added. |

> **Note:** Append rows for any additional icon packs, fonts, SDKs, or services as they are adopted.

## 3. Distribution Requirements
1. Retain this `LICENSES.md` file in the repository at all times.
2. When producing deployment artifacts, include this register or an equivalent excerpt within the release package.
3. For Apache 2.0 and MIT resources, bundle the full license text (e.g., `licenses/material-symbols.txt`, `licenses/lucide.txt`) whenever redistributing source SVGs, fonts, or code.
4. Should Creative Commons or GPL materials be incorporated, follow the attribution, share-alike, or copyleft provisions stated in those licenses.
5. Log stock imagery and video evidence (download receipts, author links) in `/licenses/media-log.md` for audit readiness.

## 4. Additional Compliance Notes
- **User-uploaded fonts/assets:** confirm licensing (desktop vs. web) before embedding.
- **Privacy & data:** once forms, analytics, or cookies go live, add a Privacy Policy & Cookie Notice describing data flows, retention, and opt-outs (GDPR/CCPA compliance).
- **Data processors:** document any vendors handling personal data (e.g., Formspree, HubSpot) and execute DPAs if required.
- **Accessibility:** follow WCAG 2.1 AA (contrast, semantic HTML, keyboard nav). Note exceptions in QA logs.
- **Trademarked logos:** check each partner/client brand book; credit or link if they require attribution. Do not modify locked-up logos without permission.
- **Third-party scripts/services:** keep a list of embeds + terms (Calendly, Typeform, Mapbox, etc.) and review their acceptable use policies.
- **Security:** if storing employee data, ensure TLS everywhere and limit access to authenticated admins; note any penetration/security tests.
- **Future additions:** append rows/notes here whenever new fonts, icons, SDKs, or media sources enter the project.

This register should accompany every release so third-party usage remains transparent and compliant.
