## 1.0.1

- Added a `revenueCatEntitlementsExpiresAtMs` custom claim mapping each entitlement in `revenueCatEntitlements` to its expiry in epoch milliseconds, or `null` when that entitlement never expires. Custom claims are only rewritten when RevenueCat sends an event, so clients can use each entitlement's expiry to tell whether the cached list is still current.

## 1.0.0

First release of the Firebase function kit, replacing the RevenueCat Firebase Extension 0.2.0.

- Runs as a 2nd gen Cloud Function, installed with `firebase functions:kits:install` or `firebase ext:migrate`.
- Runs on Node.js 24, the runtime the Firebase CLI deploys kits on.
- Same params, shared secret, Firestore documents, custom claims and Eventarc events as the extension.
- Eventarc events are published only when both `EVENTARC_CHANNEL` and `EXT_SELECTED_EVENTS` are set, and spaces in `EXT_SELECTED_EVENTS` are ignored.
