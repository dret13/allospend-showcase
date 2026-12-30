# Allospend

Split and track group expenses without being the group's unpaid accountant.

[**App Store**](https://apps.apple.com/us/app/allospend-group-finances/id6795749022) · [**Website**](https://www.allospend.app/)

> This is a showcase of the product. The source code is private.

<p>
  <img src="screenshots/dashboard.jpg" width="250" alt="Dashboard showing groups, expenses, members and upcoming tasks">
  <img src="screenshots/setup.jpg" width="250" alt="Choosing a payment provider and scanning or typing a bill">
  <img src="screenshots/split.jpg" width="250" alt="Group payment details with payment method and group size">
</p>

## The problem
One person fronts the cost of dinner, rent or a trip, then has to track and chase everyone.

## What it does
- Creates groups for friends, roommates, family, trips and teams
- Splits a bill from a scanned receipt or typed amounts
- Sends a payment link, so friends don't need the app
- Collects through Apple Pay, Cash App, Venmo or PayPal
- Shows who has paid and sends reminders

## What I did
I built it on my own: product, user experience and architecture, directing AI coding agents, testing, deployment and App Store release.

## Architecture
```mermaid
flowchart LR
    ios["iOS app (SwiftUI)"] --> api["API (Node.js, Express)"]
    web["Web app (Next.js)"] --> api
    api --> db[("MongoDB")]
    api --> pay["Payments (Stripe, PayPal)"]
    api --> push["Push (OneSignal)"]
```

On iOS it also uses Apple Pay, passkey sign-in, App Attest and Core NFC.

## Engineering practice
- 2,000+ commits since June 2025
- 1,500+ test files
- 20 GitHub Actions workflows, including secret scanning and security checks
