# SoranTube

SoranTube is a native Android app for translating pasted transcripts and SRT subtitles into Sorani Kurdish with the Google Gemini API.

## Use

1. Create your own Gemini API key in Google AI Studio.
2. Open SoranTube and enter the key.
3. Paste plain transcript text or SRT content.
4. Translate, then copy the result.

For SRT input, the app asks Gemini to preserve subtitle numbers and timestamps. The app does not fetch transcripts from YouTube URLs.

The API key is held in memory only and is not saved by the app. Your key and transcript are sent directly to Google's Gemini API for processing. Review Google's terms and the [privacy policy](PRIVACY.md) before use. Gemini API usage may incur charges under your Google account.

## Build

The Android project uses Gradle, Kotlin, and the Android SDK. The `Android build` GitHub Actions workflow builds a debug APK for pull requests and pushes to `main`.

## Website

The project landing page is `index.html`. The `Deploy website` workflow publishes it to GitHub Pages when it is merged to `main`; GitHub Pages must be enabled for this repository with GitHub Actions as its deployment source.

## Google Play release

This repository contains the native transcript/SRT translation app; it no longer wraps the Google AI Studio website. A Play release still requires a Google Play developer account, a signed Android App Bundle, store listing assets and details, and completion of Play Console's app-content and Data safety declarations. The privacy policy must be published at a public URL for the store listing.
