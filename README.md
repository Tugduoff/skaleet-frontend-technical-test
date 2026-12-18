# Money transfer app — React Native technical test

My solution to Skaleet's front-end technical test (Oct 2026): a small banking app where you send money to saved beneficiaries.
The original brief is kept unchanged [below](#introduction).

## What I built

- **Beneficiaries**: create, edit and delete them (first name, last name, IBAN), with **ISO 13616 mod-97 IBAN validation** and IBANs shown in groups of four.
- **Transfers**: pick a beneficiary from the list (or type a recipient by hand) when making a transaction; balance and history update at once.
- **Persistence**: beneficiaries, history and balance survive an app restart (AsyncStorage). The stored state is versioned (v4) and older versions are migrated on load, so an update never wipes a user's data.
- Amounts kept in **integer cents** (no floating-point rounding), English / French UI, error boundary, bottom tabs with swipe.

## Stack

React Native 0.86 · TypeScript · React Navigation (native stack + bottom tabs) · AsyncStorage · Jest + React Native Testing Library · Maestro · ESLint · Prettier · Husky + lint-staged · GitHub Actions

## Quality

- **18 Jest test files**: screens, hooks, IBAN, amounts, dates, storage migrations, i18n.
- **4 Maestro end-to-end flows** in `maestro/`: transaction, save recipient, edit and delete beneficiary.
- **CI** on every push: Prettier, ESLint, type check, Jest with coverage, `npm audit`; a second workflow builds the Android debug APK.
- Pre-commit / pre-push hooks run the same checks locally.

## Project layout

```
src/
  *Screen.tsx      Home, Transaction, Beneficiaries, Beneficiary form / detail, Cards
  hooks/           one hook per screen: state and logic out of the views
  components/      UI kit (buttons, fields, amount input, recipient picker…)
  utils/           iban, amount, date, storage (versioned persistence)
  i18n/            en, fr
__tests__/         Jest
maestro/           E2E flows
```

---

# Introduction

We're thrilled to have you at this stage of our selection process! This test is designed to assess your skills and approach to problem-solving in a practical scenario. Please carefully follow the instructions below and ensure you read through the entire document. Good luck!

# Set up the Project

A significant challenge when working with React Native is setting up a complete environment before being able to run the project. We have intentionally omitted these instructions to assess your ability to independently set up said environment.

# Technical Test

You will be working on an application that facilitates transactions to beneficiaries. To successfully complete the test, you will need to implement the following features:

- Introduce a new page to create a beneficiary, including fields for their first name, last name, and IBAN. Additionally, incorporate an IBAN validator to ensure the IBAN's validity.
- Enable the selection of a beneficiary from a list when making a transaction.
- Preserve the state of the application so that upon reopening, the list of beneficiaries, transaction history, and balance are retained.

Note: you have free rein in how you want to implement this test, give it you best shot!

# Result

Please share with us your Git repository where you have stored your implemented solution. Document all the commands needed to install and launch this project, excluding the installation of any external SDKs/platforms, our focus will remain strictly on this project.

We hope that you will enjoy taking this test, best of luck!

## Requirements

- Node >= 24 (see `.nvmrc`)
- iOS/Android SDKs and simulators/emulators set up as per the React Native environment setup guide (not covered here)

## Install

```bash
npm install
```

## Run

Start the Metro bundler:

```bash
npm start
```

In another terminal, launch the app on a simulator/emulator:

```bash
npm run ios
# or
npm run android
```

## Other useful commands

```bash
npm run typecheck   # TypeScript type checking
npm run lint        # ESLint
npm run prettier    # Check formatting
npm test            # Unit tests (Jest)
npm run test:e2e    # End-to-end tests (Maestro), app must already be running on a device/simulator
```
