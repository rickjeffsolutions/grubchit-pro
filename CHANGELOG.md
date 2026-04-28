# CHANGELOG

All notable changes to GrubChit Pro will be documented here.

---

## [2.4.1] - 2026-04-11

- Hotfix for the dietary flag cascade bug that was marking lacto-vegetarian inmates as having pork restrictions — this was causing headcount mismatches in the halal tray queue (#1337)
- Fixed an edge case in the caloric requirement engine where max-security level overrides weren't persisting after a supervisor session timeout
- Minor fixes

---

## [2.4.0] - 2026-03-03

- Overhauled the kitchen inventory reconciliation flow so end-of-week variance reports actually match what the line staff entered throughout the week; turns out we had a rounding issue that had been quietly accumulating for months (#892)
- Added per-facility budget threshold alerts — supervisors can now set a warning margin so they get flagged at 85% spend instead of finding out at 102% when it's too late
- Religious accommodation audit log now exports to the format the compliance officer actually wants instead of whatever I thought they wanted when I first built this
- Performance improvements

---

## [2.3.2] - 2025-11-19

- Patched a permissions issue where facility admins could view meal account balances across facilities they weren't assigned to — nobody reported misuse but it needed to go (#441)
- The tray count summary on the kitchen dashboard was off by one on days with modified lockdown schedules; finally tracked this down to how we were handling the census snapshot timing
- Minor fixes

---

## [2.3.0] - 2025-09-04

- Rewrote the dietary restriction conflict checker from scratch — the old logic was a mess of nested conditionals I wrote in 2023 and it couldn't handle combination restrictions (e.g. religious + medical + allergy) without producing false positives
- Caloric requirement profiles now support custody-level overrides at the individual inmate level, which several facilities had been asking for since basically forever
- Added a basic API endpoint for pulling daily meal counts into third-party commissary systems; documented it minimally, will improve this later
- Bumped a few dependencies that were embarrassingly out of date