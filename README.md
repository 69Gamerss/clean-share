# CleanShare

A small Android app that removes hidden metadata from a photo before you post it: Content Credentials (C2PA), XMP, IPTC, editing-software tags, GPS and data that phone galleries append to the file.

It is meant for your own photos with minor edits such as colour grading, where a leftover tag makes a site label the photo as AI.

## Install

1. Download the APK from [Releases](../../releases/latest). Android 10 or newer.
2. Open it on your phone and allow the install when asked.

From version 1.2 on, the app tells you when a new version is out and can download it. Android asks before it installs. On Samsung phones, Auto Blocker has to be off while you install or update.

## Use

Share a photo from your gallery to CleanShare, or open the app and choose one. It lists what it removed. Then share or save the clean copy.

- Your original is never changed.
- Your photos are never uploaded. The app goes online only to look for a new version on GitHub, once a day or when you tap Check for updates, and to download it when you tap Update.
- It has no access to your photo library. It only sees the photo you give it.
- JPEG and PNG keep their exact pixels. HEIC, AVIF and WebP are converted to high-quality JPEG.
- Rotation and colour profile are kept. JPEG and PNG also keep the date taken and the phone model.
- HDR photos become standard range.

## What it does not do

It does not remove visible or invisible watermarks, and it cannot promise how a site will label a photo. If a photo is AI-generated, follow the rules of the site you post it on and label it.

## Check a download

Every release is signed with the same key. Certificate SHA-256:

`9972e0445db90e439180ce0e2a616978d4ab16889fa15d739199a7f1c7adc14e`
