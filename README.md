# TakoonBede — Android emergency SOS app

[فارسی](README.fa.md)

> **This is a public showcase.** The source code is private and is not included in this repository.

A personal-safety Android app: shake the phone or hold the SOS button and it texts your location to trusted contacts from your own SIM — no internet needed.

**Portfolio page:** https://sohaibbasharat.pro/en/projects/takoon-bede/

## Overview

TakoonBede is a personal-safety app for Android: the user shakes the phone or holds the SOS button, and the app texts their location to trusted contacts from their own SIM, then keeps sending location updates until they stop it. I built it for the same client as SandooghYar, from September to October 2026.

Every safety feature runs on the device with no internet: shake detection, the cancellation countdown, location, SMS sending, repeated updates and Stop. An Android foreground service owns the emergency session and depends on no screen, ViewModel or network, so an internet shutdown or a server outage cannot stop an SOS.

The safety-critical logic — the emergency state machine, message templates with SMS segment counting, and the shake classifier — lives in pure Kotlin modules. A Gradle check forbids Android imports there, so they are unit-tested on the JVM without an emulator. "Sent" never means "delivered": every recipient and every SMS part is tracked separately, and the home screen only says "ready" when SMS permission, an enabled contact, a selected SIM and a valid message are all in place.

Emergency contacts never leave the device and are encrypted with Room and an Android Keystore key. Users pick the sending SIM on dual-SIM phones, tune shake sensitivity and the cancel window, and run a "safe test" that checks readiness without sending a real SMS. The Jetpack Compose UI is Persian and right-to-left throughout.

A Django/DRF backend on PostgreSQL and Redis handles only one-time-code login, referrals and support, and is never in the emergency path.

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

## Tech stack

Kotlin, Jetpack Compose, Hilt, Room, Android Keystore, Foreground Service, Python, Django, DRF, PostgreSQL, Redis, RTL UI

## My role

End-to-end design and development of the Android app and backend

_Release on Cafe Bazaar is in progress. The source code is private. The app does not replace the police or emergency services, and SMS delivery depends on the mobile network._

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

---

Built by **Sohaib Basharat** · [sohaibbasharat.pro](https://sohaibbasharat.pro/en/)
