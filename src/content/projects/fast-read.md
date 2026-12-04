---
title: Fast Read
tagline: Read one word at a time at up to 900 words per minute, from pasted text or a scanned page.
kind: ios-app
outside: true
order: 10
period: Nov 2026
date: 2026-11
phase: Personal project · outside the Academy
team: Solo
role: Design and development
platform: iPhone & iPad · iOS 17+
accent: "#2563EB"
accentOnLight: "#2563EB"
accentOnDark: "#60A5FA"
icon: ../../assets/projects/fast-read/icon.png
screenshots:
  - src: ../../assets/projects/fast-read/01-reading.jpg
    alt: Reader paused on the blue dialogue word cucumbers, with the progress bar, Resume button and speed slider
    caption: One word in the center, a progress bar you can drag, and the speed below.
  - src: ../../assets/projects/fast-read/02-dialogue.jpg
    alt: Dialogue table listing five spoken lines, each with its own color chip
    caption: Novel mode finds every dialogue line, and each one can get its own color.
  - src: ../../assets/projects/fast-read/03-dark.jpg
    alt: Reader in dark mode showing the word you. in light blue
    caption: Dark mode, with dialogue colors adjusted to stay readable.
  - src: ../../assets/projects/fast-read/04-settings.jpg
    alt: Settings with appearance, font choices and a countdown before reading
    caption: Theme, seven reading fonts and a countdown before reading starts.
stack: [SwiftUI, Observation, AppStorage, Vision, VisionKit, PhotosUI, Swift Testing]
links:
  - { label: GitHub repo, url: "https://github.com/Kenjirl/ios-rapid-serial-visual-presentation" }
---

## Overview

Fast Read shows text one word at a time in the center of the screen, so your eyes stay still while you read. This is called RSVP (rapid serial visual presentation). It started as a web app (HTML, jQuery and Tailwind), and this is the iOS version in SwiftUI. You can paste text, use the built-in sample, or scan pages with the camera or from your photo library.

## My role

Solo personal project, built on my own time outside the Academy - design, development, the app icon and the App Store listing.

## Key features

- Speed goes from 100 to 900 words per minute. Longer words and punctuation stay on screen a little longer, so sentences keep their rhythm.
- Drag the progress bar to jump anywhere, and restart, pause or stop at any time. An optional countdown gives you a moment before the first word.
- Scan pages with the document camera or pick several photos from the library. Text recognition runs on the device with Vision, and the lines are joined back into paragraphs.
- Novel mode treats text inside quotation marks as dialogue. Every line shows up in a table where you can give it its own color, so you can follow who is speaking.
- Light, dark or system theme, and seven reading fonts including Lexend and Atkinson Hyperlegible.
- Works on iPhone and iPad, with Dynamic Type, VoiceOver labels and 44 pt touch targets.
- No account, no network and no data collected. Photos never leave the device.

## How it works

The goal was full parity with the web app, so I first wrote a behavior spec from the web code, then ported it piece by piece. The text logic (splitting words, timing each word, finding dialogue, cleaning OCR output) is plain Swift with no SwiftUI, and its unit tests use expected values produced by running the original JavaScript. Playback is one `Task` that loops with `Task.sleep` and is cancelled on pause, stop or seek, and it reads the speed again for every word. The theme and font are saved with `@AppStorage` under the same keys the web app used in `localStorage`.

## Tech stack

SwiftUI, Observation (`@Observable` reader model), `@AppStorage`, Vision (`VNRecognizeTextRequest`), VisionKit (`VNDocumentCameraViewController`), PhotosUI (`PhotosPicker`), Swift Testing, bundled fonts under the SIL Open Font License. No third-party dependencies.

## Limitations

- OCR only spots a new paragraph from the gap between lines, not from indentation, and there is no progress percentage while scanning.
- Take Photo has only been tested in the simulator so far, not on a real iPhone.
- The sliders use the system style instead of the thinner custom track from the web version.

## Can be next

Testing the camera scan on real book pages, then releasing it for free on the App Store.
