# TakoonBede — Android emergency SOS app

[فارسی](README.fa.md)

> **This is a public showcase.** The source code is private and is not included in this repository.

A personal-safety Android app: shake the phone or hold the SOS button and it texts your location to trusted contacts from your own SIM — no internet needed. A «Fun» tab adds a wheel of fortune for groups of friends.

**Portfolio page:** https://sohaibbasharat.pro/en/projects/takoon-bede/  
**Live:** https://cafebazaar.ir/app/com.takoonbede.app

## Overview

TakoonBede is a personal-safety app for Android: the user shakes the phone or holds the SOS button, and the app texts their location to trusted contacts from their own SIM, then keeps sending location updates until they stop it. I built it for the same client as SandooghYar, starting in September 2026, and it is published on Cafe Bazaar.

Every safety feature runs on the device with no internet: shake detection, the cancellation countdown, location, SMS sending, repeated updates and Stop. An Android foreground service owns the emergency session and depends on no screen, ViewModel or network, so an internet shutdown or a server outage cannot stop an SOS.

The safety-critical logic — the emergency state machine, message templates with SMS segment counting, and the shake classifier — lives in pure Kotlin modules. A Gradle check forbids Android imports there, so they are unit-tested on the JVM without an emulator. "Sent" never means "delivered": every recipient and every SMS part is tracked separately, and the home screen only says "ready" when SMS permission, an enabled contact, a selected SIM and a valid message are all in place.

Emergency contacts never leave the device and are encrypted with Room and an Android Keystore key. Users pick the sending SIM on dual-SIM phones, tune shake sensitivity and the cancel window, and run a "safe test" that checks readiness without sending a real SMS. The Jetpack Compose UI is Persian and right-to-left throughout.

A Django/DRF backend on PostgreSQL and Redis handles only one-time-code login, referrals, support and the online wheel rooms, and is never in the emergency path.

After the Cafe Bazaar release the app gained an optional account: sign-up and sign-in with an SMS code, password recovery by SMS code and a session that stays signed in; support tickets, referral points, an update notice and updates through Cafe Bazaar itself. Emergency contacts can be picked from the address book, one tap takes the app out of battery optimisation so alerts are never deferred, and the last 30 days of device logs sync in the background. A separate Android app lets support staff answer tickets and approve password resets without ever seeing the user's password. The server has a Persian admin panel, monitoring with SMS alerts and a deployment with backups and automatic rollback.

The app's second tab, «Fun», is a wheel of fortune for a group of friends to decide who treats (a restaurant, ice cream, …): on one phone, or online in a room joined with a six-letter code. The group picks how many lose, and the wheel spins once per loser and removes them, so everyone left keeps an equal chance. It spins on a shake or a button, has sounds, and keeps a history of spins that can be replayed. Online draws happen on the server, each player has their own token (only its hash is stored) and rooms expire after 12 hours. For safety, shake-to-SOS is ignored only while the fun screen is open; the SOS button and any emergency in progress are untouched, the pause never applies mid-emergency, and the app's notification says so.

## Features

- SOS by shaking the phone or holding the help button
- Emergency SMS from the user's own SIM with a location link
- Repeated location updates until stopped
- Fully offline; the server is never in the emergency path
- Contacts stay on the device, encrypted with Android Keystore
- SIM selection on dual-SIM phones
- Adjustable shake sensitivity and cancel window
- "Safe test" that checks readiness without sending a real SMS
- Emergency and shake logic in pure Kotlin modules with unit tests
- Persian RTL interface built with Jetpack Compose
- Published on Cafe Bazaar, with updates through the store
- Optional account with SMS-code sign-in and password recovery
- Support tickets, referral points and an update notice
- Contacts picked from the address book and one-tap battery-optimisation exemption
- A separate support-staff app for tickets and password-reset approvals
- Persian admin panel and server monitoring with SMS alerts
- Fun tab: a wheel of fortune to pick who treats, on one phone or online with a six-letter code
- Spin by shaking the phone, with sounds and a spin history
- Shake-to-SOS paused only while the fun tab is open; the SOS button and a running emergency are unaffected

## Tech stack

Kotlin, Jetpack Compose, Hilt, Room, Android Keystore, Foreground Service, WorkManager, Python, Django, DRF, PostgreSQL, Redis, Kavenegar SMS, Nginx, RTL UI

## My role

End-to-end design and development of the Android app and backend

_Published on Cafe Bazaar. The source code is private. The app does not replace the police or emergency services, and SMS delivery depends on the mobile network._

## Screenshots

![TakoonBede home screen with the emergency help button and readiness status](screenshots/01.webp)
*TakoonBede home screen with the emergency help button and readiness status*

![Emergency monitoring and the status of SMS permission, location, SIM and contacts](screenshots/02.webp)
*Emergency monitoring and the status of SMS permission, location, SIM and contacts*

![Safe test that checks the app's readiness without sending a real SMS](screenshots/03.webp)
*Safe test that checks the app's readiness without sending a real SMS*

![Editing the emergency message with location link and time placeholders](screenshots/04.webp)
*Editing the emergency message with location link and time placeholders*

![Choosing which SIM sends the emergency SMS](screenshots/05.webp)
*Choosing which SIM sends the emergency SMS*

![Tuning shake-detection sensitivity and the alert cancel window](screenshots/06.webp)
*Tuning shake-detection sensitivity and the alert cancel window*

![The wheel of fortune in the fun tab, spinning](screenshots/07.webp)
*The wheel of fortune in the fun tab, spinning*

![The wheel's result: who lost and the forfeit](screenshots/08.webp)
*The wheel's result: who lost and the forfeit*

![Forfeit, players and number of losers, with the shake-SOS pause notice](screenshots/09.webp)
*Forfeit, players and number of losers, with the shake-SOS pause notice*

![Online play: create a room or join with a room code](screenshots/10.webp)
*Online play: create a room or join with a room code*

---

Built by **Sohaib Basharat** · [sohaibbasharat.pro](https://sohaibbasharat.pro/en/)
