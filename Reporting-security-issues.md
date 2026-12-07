# Reporting security issues

The full policy is in [SECURITY.md](https://github.com/sam27697/ludo/blob/main/SECURITY.md).

**Please do not open a public issue, pull request or discussion for a security problem.**

## How to report

1. Open the repository's **Security** tab.
2. Choose **Report a vulnerability**.
3. Describe the problem, the affected version, and the steps to reproduce it.

Direct link: <https://github.com/sam27697/ludo/security/advisories/new>

## What to expect

- Acknowledgement within 3 working days.
- An assessment and a planned fix date within 10 working days.
- Credit in the release notes once a fix ships, unless you prefer to stay anonymous.

## In scope

- The Android app and the game server
- Room creation and joining
- **Dice fairness**: any record that fails verification, any way to predict or influence a roll, or any reveal published early ([[How fairness works]])
- Accounts, and anything that lets one player see or change another player's game or data

## Out of scope

- Denial of service by flooding
- Social engineering
- Problems in third-party services not caused by this code

## Supported versions

Only the latest release of the Android app and the server build currently deployed. Fixes land on `main` and ship in the next release.
