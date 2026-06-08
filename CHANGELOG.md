# CHANGELOG

All notable changes to FinBreak Cert are documented here.

---

## [2.4.1] - 2026-05-19

- Fixed a regression in the sea lice count aggregation that was causing threshold breach alerts to fire incorrectly on farms with multiple cage sites (#1337). This one was embarrassing, sorry.
- Vet sign-off tokens were expiring 12 hours earlier than intended in certain timezone configurations — patched the UTC offset handling in the auth middleware
- Minor fixes

---

## [2.4.0] - 2026-04-02

- Movement certificate PDF generation now pulls directly from the water temperature sensor feed instead of requiring manual entry; tested against a few sites running Aquamonitor hardware and it's holding up well (#892)
- Added support for multi-farm batch declarations under a single biosecurity zone event — this was the most-requested thing since basically forever and I finally sat down and did it properly
- Disease event reports now validate against the updated NAAHS field codes before submission so you don't find out something's wrong when the regulator bounces it back (#881)
- Performance improvements

---

## [2.3.2] - 2026-01-14

- Patched the inter-farm transfer form so that fallback species lookup doesn't silently drop Atlantic salmon smolt classifications into the "other salmonid" bucket (#441). How this survived QA I genuinely do not know
- Regulator export now includes the amended zone boundary metadata fields that a couple of users got compliance notices over — should be retroactively fixable via the re-export button on old records

---

## [2.2.0] - 2025-08-30

- Rewrote the vet workflow queue from scratch; the old implementation had a race condition that occasionally ate sign-off confirmations under load and nobody noticed for three months (#399)
- WhatsApp-to-cert import wizard (beta) — paste in a movement agreement message, it parses out the key fields and pre-fills the certificate. Works maybe 80% of the time, which is already better than nothing
- Added dark mode because I got tired of my own complaints about using this at 5am before site visits