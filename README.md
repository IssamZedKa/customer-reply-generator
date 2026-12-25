# Customer Reply Generator

![Cover](cover.jpg)

**Live demo:** https://issamzedka.github.io/customer-reply-generator/
**Portfolio:** https://issamzedka.github.io/issam-services/

## Problem

Support teams rewrite the same replies for delivery, returns and sizing questions every day.

## Solution

Generates polite, on-brand customer replies in English and Arabic from a short prompt and tone selection.

## Features

- Reply drafts in English and Arabic
- Tone selection (friendly, formal, apologetic)
- Common e-commerce scenarios built in
- One-click copy

## How it works

1. Pick scenario + tone
2. Reply generated
3. Agent edits and sends

## Tech stack

HTML, CSS, JavaScript (static demo)

## Repository structure

```text
.
├── index.html          # Live demo (GitHub Pages entry point)
├── docs/
│   ├── architecture.md # System design and data flow
│   └── setup.md        # Local run + production setup
├── .gitignore
└── README.md
```

## Running locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Production version

This repository is the interactive demo. The production build connects the
same flow to real systems (store platform, WhatsApp Business API, CRM/Sheets,
n8n workflows) with the client's own credentials — see
[docs/setup.md](docs/setup.md). No real customer data or credentials are
stored in this repository.

## Author

**Issam ZedKa — ZedKa Automation**
AI automation for e-commerce: WhatsApp orders, COD confirmation, automatic
invoices and fast customer replies for Shopify and WordPress/WooCommerce.
