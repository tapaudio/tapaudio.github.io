---
typora-root-url: ../
typora-copy-images-to: ../image
layout: private
title: ChordAhead Privacy Policy
date: 2026-12-05 00:00
permalink: /privacy/chordahead/en/
---

## ChordAhead Privacy Policy

Effective date: December 8, 2026

ChordAhead is a loop-first music practice coach designed to work without an account. Most practice and analysis features run on your device; however, cloud stem separation, diagnostics, and MetricKit do send limited data to the service we operate. This policy explains what stays on your device, what leaves it, how long server-side copies are kept, and the controls you have.

### On-device analysis and your local library

ChordAhead analyzes chords, tempo, and repetition patterns on your device. Files you import, recordings you save, and practice results such as loops, passes, practice tempo, and mastery are stored in the app's local library. They are not uploaded in the background.

Audio leaves the device only when you explicitly request cloud stem separation. Separately, diagnostic logs may include file names and practice interaction data as described below, but they never include the audio itself.

### Cloud stem separation

Cloud stem separation is the only feature that uploads audio, and it runs only when you ask for it. When you request stem separation for a song, ChordAhead uploads the song's audio and file name to the processing service we operate so that the service can separate and return the stems. If the source is a video, the audio is extracted first and the video itself is not uploaded.

The uploaded source audio is deleted about 10 minutes after processing finishes. Separated stem files on the server expire within 24 hours. Stems downloaded back to your device remain in the app's local library until you delete the song or the app. Operational service metadata — such as task and ledger records, file name, format, size, checksum, and related technical records — may be retained after the audio files expire and currently has no fixed deletion period.

### Diagnostics and MetricKit

ChordAhead uses Apple's MetricKit framework and a hub operated by the developer to understand crashes, hangs, playback problems, analysis failures, and performance issues.

MetricKit automatically sends system-generated crash, hang, and performance payloads when iOS makes them available. These payloads can include crash or diagnostic stacks, aggregated launch, memory, energy, and performance metrics, and technical metadata such as app version, OS version, and device model. ChordAhead does not provide an in-app switch for MetricKit, and MetricKit records currently have no fixed server-side retention period.

The app also keeps a local diagnostic journal. Depending on what happens in the app, that journal may include file names, audio format and duration, practice interactions such as loop ranges, pass counts, tempo settings and mastery values, playback events, engine errors, app version, OS version, and device model. It does not contain the audio itself.

Automatic uploads of the app's diagnostic journal are on by default. You can turn them off at any time in Settings › Diagnostics. Sending a diagnostic log manually is a separate action and counts as your explicit consent for that upload. Uploaded diagnostic log copies are deleted from the server within 30 days. On your device, journal entries older than 7 days are removed, and the journal is also truncated when it reaches its size limit.

### Pseudonymous service identifiers

The cloud service issues random pseudonymous subject identifiers to authenticate uploads and associate a stem-separation task or diagnostic upload with the same app installation. The identifier used for diagnostics and MetricKit is currently separate from the identifier used for stem separation.

ChordAhead does not use your name, email address, Apple ID, IDFA, or a hardware device identifier for these services. However, because these persistent pseudonymous identifiers can connect records to the same app installation, we treat data associated with them as linked to you for privacy-disclosure purposes. These service identifiers currently have no fixed server-side deletion period.

### Microphone and recordings

The microphone is used for the tuner and for recording practice takes. Nothing is saved unless you choose to save a take. Saved recordings stay in the local library unless you explicitly request cloud stem separation for them. You can revoke microphone access at any time in iOS Settings.

### Purchases

Purchases, including subscriptions and the lifetime option, are processed by Apple through the App Store. We do not see or store your payment information.

### Advertising, analytics, and tracking

ChordAhead has no advertising and no third-party analytics or tracking SDKs. We do not sell personal information, use data for advertising, or use it for cross-app tracking. The data described in this policy is used to provide cloud stem separation and to diagnose stability, playback, analysis, and performance problems.

### Data sharing

We do not sell personal information. For ChordAhead's own services, data leaves your device only in the cases described above: audio and file names you explicitly submit for stem separation, diagnostic journal uploads, and MetricKit diagnostic or performance payloads. We may disclose information if required by law.

### Deleting your data

You can delete songs and their practice data from the local library at any time. Deleting the app removes the app's local library and local diagnostic journals. These actions do not erase diagnostic, telemetry, or service metadata already uploaded to the server. Server-side audio copies expire under the stem-separation retention limits described above.

### Children

ChordAhead is not directed at children under 13, and we do not knowingly collect personal information from children. The app has no account system and does not require personal information to use.

### Changes to this policy

If we change this privacy policy, we will post the updated version on this page and update the effective date above. Please check this page from time to time for the latest version.

### Contact

Privacy and support contact: tapaudio@qq.com. If you contact us by email, we use your email address and the contents of your message to respond to and handle your request.
