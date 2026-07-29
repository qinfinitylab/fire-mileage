---
title: FIRE Mileage
---

# FIRE Mileage

A private, offline mileage log for people who deduct vehicle miles on their taxes:
rental-property owners and the self-employed.

Log a trip in about ten seconds, keep accurate odometer history year after year, and
see your deduction in real dollars using the IRS standard mileage rate.

- **Private.** No account, no ads, no analytics, no tracking. Your data stays on your
  iPhone, and on your own private iCloud if you turn on backup.
- **Offline.** No internet connection required for anything.
- **One purchase.** No subscription.

## Links

- [Support](./support/)
- [Privacy Policy](./privacy/)

## Contact

Questions or feedback: [q.infinitylab@gmail.com](mailto:q.infinitylab@gmail.com)

---

*FIRE Mileage helps you keep records and estimate the standard-mileage deduction. It is
not tax advice; consult a tax professional about your situation. Part of the FIRE app
series.*

## Feedback pipeline (developer note)

In-app feedback posts to the shared Cloudflare Worker
(`qinfinitylab/feedback-worker`) which files labeled issues in this repo and
commits assets under `feedback-assets/`. App-side config:
`Features/Feedback/FeedbackClient.swift`. Secrets and rotation notes:
FIRE-Biz-iOS `docs/deploy.md`. Before the next App Store submission, declare
Diagnostics → "Other Diagnostic Data" and User Content → "Other User Content"
(not linked, App Functionality) in the privacy label.
