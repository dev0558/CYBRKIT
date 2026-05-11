# CYBRKIT

*A security utility belt for your iPhone.*

A dark themed iPhone app for the everyday encoding, hashing, and password work I keep doing on my laptop and wishing I had on my phone. Encode. Decode. Hash. Generate. Copy. Move on.

Built in a few hours with Expo and React Native because my MacBook is not always within reach.

## What's inside

* **Base64** encoder and decoder
* **Hash generator** producing MD5, SHA1, SHA256, and SHA512 from a single input
* **URL encoder and decoder**
* **Password generator** with adjustable length and a symbols toggle
* One tap copy on every output
* Dark UI with monospace output

## Why I built it

A lot of my work as a security engineer comes down to small encoding and hashing tasks. Decoding a base64 string in a log line. Verifying a file hash. Generating a strong password for a service account. Encoding a URL parameter. None of that is hard, but doing it on a phone usually means random websites I do not fully trust.

CYBRKIT puts the basics in one app, fully offline, on the device I always have on me.

## Demo

See the walkthrough video on my LinkedIn post.

## Tech under the hood

* React Native and Expo SDK 54
* TypeScript
* expo-router for navigation
* crypto-js for cryptographic operations
* expo-clipboard for native iOS copy
* Fully offline. No backend. No analytics. No telemetry.

## Platform

iOS only. Tested on iPhone via Expo Go.

## Status

Personal project. Source code is private for now. Happy to chat about the build, design choices, or collaboration. Reach out on LinkedIn.

## Author

Bhargav Raj Dutta
Security Engineer, Dubai
GitHub: @dev0558
