# POC scope: real, stand-in, out of scope

Legend: **Real** = fully implemented against the database. **Stand-in** = looks real, touches no
external system, deterministic and labelled `STAND-IN` in code. **Out of scope** = not built.

| Capability | POC status | Stand-in behaviour | Feature |
|---|---|---|---|
| Phone + OTP login | Stand-in (code delivery only) | No message sent; the code is always the configured demo code and the screen says so. Customers self-register with any valid number; partner and agent numbers must be registered by an admin; admins come from demo data. A demo-only panel on each sign-in screen lists that role's accounts | 001 |
| Browse / search / filter kitchens | Real | Search suggestions while typing added in 003 | 001, 003 |
| Partner menu, prices, availability, hours | Real | | 001 |
| Admin onboarding of partners and agents | Real | FSSAI / hygiene verification is a stand-in: the admin records a reference and marks it verified; no registry lookup | 001 |
| Bilingual interface and content | Real | Kannada interface strings were model-drafted and adjudicated with a glossary; no native-speaker review yet | 001 |
| Cart, address, checkout | Real | | 002 |
| Payment (UPI, cash on delivery) | Stand-in (UPI) | UPI shows a demo confirmation sheet and always succeeds with a `DEMO-UPI` reference; nothing is charged. Cash on delivery is real: the agent confirms collecting the grand total; no money moves through the platform | 002 |
| Order lifecycle across roles | Real | Updates reach other screens by 10-second polling, not push. An unanswered order is rejected automatically ("kitchen did not respond") when next read after the acceptance window | 002 |
| Manual delivery assignment by admin | Real | | 002 |
| SMS / WhatsApp status updates | Stand-in | In-app message log instead of outbound messages | 002 |
| Tracker map | Stand-in | Static map with kitchen and customer pins; no GPS | 002 |
| Map search and reverse geocoding | Real | OpenStreetMap Nominatim behind an adapter, no paid keys; a deterministic stand-in adapter is used in tests | 002 |
| Landmark voice note on addresses | Stand-in | Recorded, stored with the address and played back to the customer, the assigned agent and admins; never transcribed | 002 |
| Expected delivery time | Stand-in | Per-kitchen preparation minutes set by the admin (default 25) plus a flat delivery-minutes setting (default 15); not based on distance, traffic or kitchen load | 002 |
| Loud new-order alert for partners | Stand-in | In-app tone repeating while any partner screen is open, after one tap to allow sound, plus a highlighted banner; no push | 002 |
| Visual design system and layout checks | Real | Automated checks for sideways scroll, hit areas and fixed bars run in the e2e gate | 003 |
| Payout and settlement summaries | Out of scope | Spec and plan exist on branch `004-settlement`; not implemented | 004 (not merged) |
| Installable app (PWA) | Out of scope | Specified in 004; not implemented | 004 (not merged) |
| Kannada voice prompts | Out of scope | | |
| Ratings with voice note | Out of scope | | |
| Live GPS tracking, push notifications, offline mode | Out of scope | | |
| WhatsApp / phone ordering channel, operator placing orders for callers | Out of scope | | |
| Scheduled orders, coupons, loyalty, in-app chat | Out of scope | | |
