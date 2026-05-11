# CYBRKIT

*An iOS toolkit for the people who think in payloads.*

A dark themed iPhone app for the everyday stuff I keep doing on my laptop and wishing I had on my phone. Encode. Decode. Hash. Generate. Copy. Move on.

Built in a few hours with Expo and React Native because my MacBook is not always within reach.

## What's inside

* **Base64** encoder and decoder
* **Hash generator** producing MD5, SHA1, SHA256, and SHA512 from a single input
* **URL encoder and decoder** for payload crafting
* **Password generator** with adjustable length and a symbols toggle
* One tap copy on every output
* Dark hacker UI with monospace output

## Why I built it

Half my CTF days look like this: SSH into a box, grab a base64 string, decode it on my laptop, copy a hash, paste it into hashcat, repeat. When I am stuck in a meeting or on the metro, none of that works. CYBRKIT puts the basics on my iPhone.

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
