# QR Code Generator

A free, browser-based QR code generator web app. Everything runs locally in your browser — no sign-up and no data is sent to a server.

## Features

Create QR codes for:

- Website URLs
- Plain text
- WhatsApp chats
- Wi-Fi networks
- Email
- Phone calls
- SMS messages
- Contact cards (vCard)
- Locations
- Social profiles

Customisation includes:

- Live preview while you type
- Colour presets and custom QR/background colours, with contrast warnings
- Square, rounded, and dots module shapes
- Centre text or an uploaded logo
- Frame styles with an editable "Scan Me" label
- Error-correction level and quiet-zone controls

Download your QR code as PNG (512 / 1024 / 2048 px) or SVG, copy it as an image, or open a poster/print view.

## Run it

Open `index.html` in any modern browser, or serve the folder with any static host (for example GitHub Pages).

## Tech

Single self-contained HTML file using the MIT-licensed
[qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) library
by Kazuhiko Arase, bundled inline.
