---
# DRAFT CONTENT: check every line below matches what you will actually teach.
order: 3
title: Android app security
description: A live, small-batch course on protecting Android apps against rooting, method hooking and runtime tampering.
tagline: Protect your apps against rooting, method hooking and runtime tampering.
level: Advanced
duration: 3 weeks
sessions: 6 live sessions
schedule: Weekends
price: "₹4,499"
next_batch: ""
status: open
for_you:
  - Android developers on fintech, banking or gaming apps, where tampering costs money
  - Engineers who want to understand how apps actually get attacked
prerequisites:
  - Comfortable with Kotlin or Java on Android
  - A rough idea of how an APK is built
  - An emulator or spare device you can root (I'll show you how)
outcomes:
  - How Frida and Xposed hooking works
  - Root and hook detection that holds up
  - Runtime code integrity checks
  - Server-side attestation and response
project: A security module for an app that detects root, hooking and tampering, and reports it to your server so the server decides what to do.
syllabus:
  - title: How attackers see your app
    topics:
      - APK structure and decompiling with jadx
      - Rooting and Magisk
      - Hooking an app live with Frida and Xposed
  - title: Detection on the device
    topics:
      - Root detection that holds up
      - Detecting Frida and Xposed hooks
      - Native checks and runtime code integrity
  - title: Trust the server, not the device
    topics:
      - Play Integrity API attestation
      - Verifying on the server and choosing a response
      - Obfuscation with R8 and layering your defences
blog_posts:
  - method_hooking_root_android
---
