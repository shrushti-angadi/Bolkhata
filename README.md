# BolKhata
A voice-based credit ledger for small shops.

## Problem
Shopkeepers note credit sales in notebooks, which is slow and easy to lose.

## Features
- Speak an entry in Kannada, Hindi or English, or type it
- Check and edit before saving
- Customer balances and history (stored in the browser)
- WhatsApp reminder and daily spoken summary

## Run
    python -m http.server 8000
Open http://localhost:8000 in Chrome.

## Current limits
Entries are understood with simple rules (name first, then amount). AI understanding is planned.
