# CardScan – Visiting Card Scanner (Android)

An Android app that **scans a visiting card and saves it as a phone contact in seconds**. Take a photo (or pick one from the gallery), the app reads the text on-device, fills in the contact details, you review them and tap save.

**Website:** https://tecson-7.github.io/cardscan/ · **Download:** [Latest release](https://github.com/Tecson-7/cardscan/releases/latest)

---

## Tech Stack

| Layer | Technology |
|---|---|
| App | React Native, Expo, TypeScript |
| Text recognition | Google ML Kit (on-device) |
| Device features | Expo Image Picker (camera/gallery), Expo Contacts |
| Build | EAS Build (Android APK) |
| Website | HTML, CSS, hosted on GitHub Pages |

## Features

- **Scan with camera or import from gallery**, with a review screen (retake / confirm)
- **On-device OCR** – works offline, no image is uploaded anywhere
- **Smart field extraction** – name, job title, company, up to two phone numbers, email, website and address, using regex and keyword rules tuned for Indian cards (labels like "Mob:", PIN codes, city names)
- **Editable form** – fix any field before saving
- **Save straight to phone Contacts**
- Dark UI with a custom app icon and splash screen; only the permissions it needs (camera, photos, contacts)

## How It Works

```
Camera / Gallery ──▶ Review (✓ / ✕) ──▶ ML Kit OCR (on-device) ──▶ Field parser ──▶ Edit form ──▶ Contacts
```

## This Repository

This repository hosts the CardScan **website** (`index.html`, `privacy.html`) and the **APK releases**. The app's source code will be added here.

## Privacy

All processing happens on the phone. See the [privacy policy](https://tecson-7.github.io/cardscan/privacy.html).

## Author

**Tecson T** – Software Developer (Fresher) · [GitHub](https://github.com/Tecson-7)
