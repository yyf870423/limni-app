# Limni — Privacy Policy

_Last updated: May 31, 2026_

Limni is an independent, locally-stored iOS app that respects your privacy. We don't have servers, we don't track you, and we don't sell or share anything about you.

## What we collect

**Nothing about you, ever.**

Limni is a fully on-device app. We do not collect, store, or transmit any personally identifiable information. We don't have user accounts, we don't ask for an email address, and we don't run any analytics or tracking code.

## What's stored on your device

The following data is stored locally on your device only, in iOS's standard `UserDefaults` system. It never leaves your phone:

- **Reading progress** — which lesson you're on and roughly how far you've scrolled. Used to power the "Continue" card.
- **Purchase entitlements** — a list of which courses you've unlocked. Verified separately and authoritatively by Apple's App Store servers; we store a local copy so the app can work offline.
- **Onboarding state** — whether you've seen the first-launch screens.

You can erase all of this at any time from the in-app Profile tab → Reset (in debug builds), or by deleting the app.

## In-app purchases

When you purchase a course, the transaction is handled entirely by Apple's StoreKit. We never see your payment method or billing information — Apple processes the transaction and returns a verified receipt to the app, which records that the course is unlocked. We rely on Apple's standard purchase-restoration mechanism for re-syncing across devices via your Apple ID.

For more on Apple's billing privacy, see [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

## Crash reports / analytics

We do **not** use any third-party crash reporting (Crashlytics, Sentry, etc.), analytics (Firebase, Mixpanel, Amplitude, etc.), advertising frameworks, or tracking SDKs. The only network calls the app makes are to Apple's StoreKit servers for purchase verification and product loading. That's it.

## Children

Limni is intended for general audiences and does not knowingly collect any data, including from children under 13.

## Changes to this policy

If we ever change what's collected (we don't plan to), the updated policy will be posted at this URL and the "Last updated" date above will change.

## Contact

Questions about this policy? Email **hello@limni.app**.

---

_Limni is built by an independent developer. The app is sold through the Apple App Store under the terms of Apple's standard EULA._
