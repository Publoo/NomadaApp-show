<div align="center">

<img src="screenshots/banner.png" alt="Nómada BeerPass Club" width="100%" />

# Nómada — BeerPass Club

**The loyalty app for Cervecería Nómada, a craft-beer taproom in Hermosillo, Sonora, Mexico.**

[App Store](https://apps.apple.com/app/id6845741055) · [Google Play](https://play.google.com/store/apps/details?id=com.cervecerianomada.app) · [nomadahmo.com](https://nomadahmo.com)

![Expo](https://img.shields.io/badge/Expo_SDK_57-000020?logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-live-000000?logo=apple)
![Android](https://img.shields.io/badge/Android-live-3DDC84?logo=android&logoColor=white)

</div>

> This is a public showcase. The source code lives in a private repository because it runs a real business with real customer balances.

---

## What it is

Customers sign up and get a **BeerPass**, which is a personal QR code. Each time they pay at the tap, the bartender scans it and the customer earns cashback in **NMXN** (Nómada pesos) to spend freely on beer, seasonal cans or merch.

## Features

It's a single app with two roles:

| Customer                                                 | Bartender                                                          |
| -------------------------------------------------------- | ------------------------------------------------------------------ |
| Personal QR you can spin, or tap for a brightness boost  | QR scanner to charge a ticket or redeem a reward                   |
| Live NMXN balance and activity history                   | Quick-price buttons, no calculator needed                          |
| Rewards catalog that shows what you can and can't afford | Merch tracked separately at its own rate                           |
| In-app account deletion                                  | Cashback rates, promos and rewards change live, with no app update |

## Screenshots

<div align="center">
<table>
  <tr>
    <td align="center"><b>Login</b><br/><br/><img src="screenshots/login.png" width="200" /></td>
    <td align="center"><b>BeerPass</b><br/><br/><img src="screenshots/beerpass.png" width="200" /></td>
    <td align="center"><b>Activity</b><br/><br/><img src="screenshots/activity.png" width="200" /></td>
    <td align="center"><b>Rewards</b><br/><br/><img src="screenshots/rewards.png" width="200" /></td>
  </tr>
</table>
</div>

## Tech stack

|                   |                                                                                                       |
| ----------------- | ----------------------------------------------------------------------------------------------------- |
| **Mobile**        | **Expo SDK 57** · **React Native** (New Architecture) · **React 19** · React Navigation               |
| **Motion & feel** | **Reanimated 4** · Gesture Handler · Expo Haptics · Expo Brightness                                   |
| **Backend**       | **Firebase Auth** · **Cloud Firestore**                                                               |
| **Security**      | **Firestore Security Rules** · Firebase Emulator test suite                                           |
| **Delivery**      | **EAS Build & Submit** · App Store · Google Play                                                      |
| **Web**           | **Firebase Hosting** · **Cloudflare** · iOS Universal Links / Android App Links · custom-domain email |

## Engineering highlights

### A ledger the client can't cheat

The app writes straight to Firestore, which makes the security rules the backend.

- Every balance change is written atomically with its own linked transaction record.
- Only staff can add balance points to members.
- Every different transaction is typed with its own icon.
- Server-side amount caps for every transaction.
- Customers read only their own data and can't change their balance.
- Double-charge protection on the scanner.
- 78 automated rules tests run against the Firebase emulator to cover these cases.

### Live configuration

Easy to manage cashback rates by weekday, merch rate, quick prices, welcome bonus and rewards live in Firestore. Once the admin changes them in the app every phone updates instantly.

## Project delivery

The journey went through Mar – Dec 2026 as a Sole developer, from start to finish.

| Phase               | Delivered                                                             |
| ------------------- | --------------------------------------------------------------------- |
| **Discovery & MVP** | Requirements with the client, working prototype tested by staff       |
| **Product build**   | Customer and bartender apps, rewards system, admin tools              |
| **Security & QA**   | Hardened database rules, automated test suite                         |
| **Launch**          | Published on the App Store and Google Play, website and branded email |

---

Designed, built and launched by [@publoo](https://github.com/publoo) for Cervecería Nómada, Hermosillo, Sonora.
