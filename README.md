# CliNeat Health Form

A multilingual medical history and health declaration form for aesthetic clinics.

## Features

* Hebrew, English, and Russian
* Medical history checklist
* 33 medical questions
* QR code generation
* Save or share the QR code as an image
* Mobile-friendly design
* RTL support for Hebrew
* No backend or database required

## Files

```text
index.html
translations.js
README.md
```

## How to Use

Open `index.html` in a modern web browser.

For local testing, run:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Privacy

The form does not send information to a server. Answers are stored inside the generated QR code.

The QR code may contain medical information and should be handled securely.

## Medical Disclaimer

This project is a documentation tool only. It does not provide medical advice or replace professional clinical judgment.

## About

Part of the **CliNeat** clinic-management project for aesthetic practitioners.
