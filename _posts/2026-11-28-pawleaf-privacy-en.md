---
typora-root-url: ../
typora-copy-images-to: ../image
layout: private
title: PawLeaf Privacy Policy
date: 2026-11-28 00:00
permalink: /privacy/pawleaf/en/
---

## PawLeaf Privacy Policy

Effective date: November 28, 2026

PawLeaf is designed to be useful without an account. We collect only the data needed to provide plant identification, pet-safety reference, and app reliability.

### Photos and plant identification

When you choose to scan or import a plant photo, that photo is used to identify the plant and produce a pet-safety verdict. Before identification, PawLeaf normalizes the image on your device: it reduces the image size, bakes orientation into the pixels, and re-encodes the image so embedded EXIF, GPS, and camera metadata are removed.

If online plant identification is enabled, the normalized photo is transmitted through PawLeaf's self-hosted secure proxy to the plant-identification service so it can return candidate matches. The proxy forwards the image for the identification request and does not save the photo. Photos are not used for advertising or tracking.

### Device authentication and abuse prevention

To use the shared identification proxy, PawLeaf registers the app installation with our self-hosted hub and stores the resulting credential in the device Keychain. The hub uses a pseudonymous device identifier, and may use network information such as IP address transiently, to authenticate requests, enforce rate limits, and prevent abuse. We do not use this identifier for advertising or cross-app tracking.

### Saved plants

Plants you save to My Plants are stored locally on your device. They are not uploaded to our servers.

### Camera and photo library access

Camera access is used only when you choose to photograph a plant. Photo library access is used only when you choose an existing photo for identification. PawLeaf does not scan your photo library in the background.

### Purchases

If you make a purchase, it is processed by Apple through the App Store. We do not see or store your payment information.

### Diagnostics

PawLeaf may collect crash and performance diagnostics through Apple's MetricKit framework and may transmit those diagnostic reports to our self-hosted support infrastructure. Diagnostics are used only to fix reliability and performance problems. They are not used for advertising or cross-app tracking.

### Data sharing

We do not sell personal information. We do not share photos or diagnostic data with third parties except as needed to provide the identification service or as required by law. Plant identification is performed using the PlantNet service through our proxy; the PlantNet API key is held only on the server, not in the app.

### Contact

Privacy and support contact: tapaudio@qq.com
