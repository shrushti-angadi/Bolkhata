# BolKhata
A voice-based credit ledger for small shops. Speak to write, speak to ask.

## Problem
Shopkeepers note credit sales in notebooks, which is slow and easy to lose.

## Features
- Speak an entry in Kannada, Hindi or English, or type it
- Check and edit before saving
- Ask a customer's balance and hear the answer
- Send a receipt or reminder on WhatsApp
- Customer balances and history (stored in the browser)
- Spoken daily summary in the selected language

## Run
    python -m http.server 8000
Open http://localhost:8000 in Chrome.

## Current limits
Entries are understood with simple rules (name first, common number words). AI understanding is planned.
Data stays in one browser. Voice support depends on the browser and device.
