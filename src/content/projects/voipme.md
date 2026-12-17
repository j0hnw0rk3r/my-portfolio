---
title: VoIPMe
tagline: A mobile SIP softphone for your own PBX or SIP provider, with push-woken calls.
description: |
  VoIPMe is a bring-your-own-PBX SIP softphone for iOS and Android with a native call
  screen, backed by a push relay and hosted SIP registrar that wake the app on incoming
  calls, a NestJS API, and a WebRTC web client.
stack:
  - Flutter
  - SIP / PJSIP
  - CallKit
  - WebRTC
  - SIP.js
  - NestJS
  - TypeScript
  - PostgreSQL
  - Redis
  - Next.js
year: 2026
featured: true
demo: https://voipme.online
role: Freelance
---

## Overview

VoIPMe connects to a company's existing PBX or SIP trunk (Asterisk, FreePBX, 3CX,
Twilio, Telnyx and others) and behaves like a desk phone on that system. Mobile OSes
suspend background apps, so incoming calls are delivered through PushKit and FCM pushes.

## What's in the platform

- **Mobile app:** Flutter with PJSIP and CallKit, Opus and G.711 audio, DTMF, hold, mute, call history
- **Push relay:** stateless Node service translating PBX webhooks into APNs and FCM pushes
- **SIP registrar:** hosted registrar that keeps a user's PBX registration alive while the phone sleeps
- **API:** NestJS + Prisma + Redis with tiered plans, tenant provider keys, team members, and app version management
- **Web client:** Next.js 15 with SIP.js and WebRTC, sharing the mobile design system
- **Marketing site:** [voipme.online](https://voipme.online)
