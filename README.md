# Estimator: Quotes & Invoices

A lightweight, zero-install quotation and invoice builder for freelance web projects. Fill in a form on the left, see a polished, client-ready document update live on the right, and export it as a print-perfect A4 PDF.

![Estimator screenshot](docs/screenshot.png)

## Features

- **Live editor and preview.** Every field updates the proposal as you type.
- **Client-ready PDF.** Print and save to PDF with A4 layout and clean page breaks. The dark cover and accents print in full colour.
- **Value-based pricing.** Each deliverable group shows a standard value, then a total value, a discount label, the final package price and "You save". You can switch values off for a price-only quote.
- **Automatic payment schedule.** Milestone amounts are calculated from the package price and percentages. The editor warns you when the percentages don't add up to 100%.
- **Complete proposal sections:**
  - cover and highlight stats
  - project overview
  - pages and scope
  - what's included
  - technology
  - investment
  - payment schedule
  - timeline with milestones
  - third-party costs
  - optional add-ons
  - client requirements and exclusions
  - terms
  - signature block
- **Invoices in the same design.** Bill a finished project with:
  - pages delivered, listed with their URLs
  - work delivered and technology used
  - charges (qty × rate), with an optional discount and tax such as GST
  - payments received and the balance due
  - handover and access details, and notes
  - bank or UPI payment details, shown only while a balance is still due

  The status switches automatically between "Payment due", "Partially paid" and "Paid in full".
- **Multiple documents.** Quotes and invoices save automatically in your browser. You can create, duplicate, switch between and delete them.
- **Portable.** Export or import any quote or invoice as JSON for backup, version control or reuse on another machine.
- **Brandable.** Set the accent colour, currency code and symbol, and your own details.
- **No dependencies.** Plain HTML, CSS and JavaScript. There's no build step, framework or server.

## Quick start

1. Clone the repository:
   ```bash
   git clone git@github.com:HensalDeon/ESTIMATOR.git
   cd ESTIMATOR
   ```
2. Open `index.html` in any modern browser by double-clicking it, or serve the folder with a local server such as VS Code Live Server.

That's it. There's nothing to install.

## Workflow

1. Click **New quote** or **New invoice** to start from the default template.
2. Fill in **Client** and **Quote details**, which include the quote number, date, validity and currency. For invoices, fill in **Billed to** and **Invoice details** instead.
3. Adjust scope, deliverables, pricing and the timeline in the editor sections. List sections can be added, removed and reordered with the ↑ ↓ ✕ buttons.
4. Click **Hide editor** to review the full proposal as the client will see it.
5. Click **Print / Save PDF** and choose **Save as PDF**. The file name defaults to `Quotation <number> - <client>` or `Invoice <number> - <client>`.

### Getting the best PDF

In the browser's print dialog:

- **Destination:** Save as PDF
- **Paper size:** A4
- **Margins:** Default
- **Background graphics:** On, needed for the dark cover and accents

Each printed page gets its own footer (your name, document number and "Page X of Y"), which replaces the browser's default URL and date headers. Chrome and Edge give the most accurate results.

## Customising the default template

Every new quote starts from `createDefaultQuote()` in [`template.js`](template.js), and every new invoice from `createDefaultInvoice()`. Edit them once to set up your standard offer. The quotation keys are:

| Key | What it controls |
| --- | --- |
| `from` | Your name, tagline, email, phone and website |
| `meta` | Title, subtitle, numbering, validity days, currency, accent colour, value display |
| `intro`, `overviewNote` | Project overview paragraphs and the highlighted callout |
| `highlights` | The stat strip under the cover, for example "90+ PageSpeed target" |
| `pages` | Pages in scope and the key sections of each |
| `groups` | Deliverable groups, each with a standard `value` and an `items` list |
| `tech` | Technology and setup tags |
| `pricing` | Package price, discount label and pricing note |
| `payment` | Payment milestones and percentages, which should total 100 |
| `timeline` | Phases, durations and milestone flags |
| `thirdParty` | Costs the client pays directly, such as domain and hosting |
| `addons` | Optional upsells with a price and unit |
| `clientProvides`, `exclusions`, `terms` | Requirements, exclusions and terms, as plain string lists |
| `acceptance` | Sign-off text above the signature lines |

Invoices reuse `from`, `client`, `meta`, `intro`, `highlights`, `pages`, `groups` and `tech`, and add these keys:

| Key | What it controls |
| --- | --- |
| `lineItems` | Charges, each with a `title`, `desc`, `qty` and `rate` |
| `totals` | Optional discount amount and tax label and rate |
| `payments` | Payments received, with a date, method and amount |
| `handover` | Handover and access items. Never put passwords here. |
| `paymentInfo` | Bank or UPI details, shown only while a balance is due |
| `notes`, `closing` | Notes list and closing message |

Changes to `template.js` apply to **new** documents only. Documents you've already saved keep their own content.

## Data and privacy

- Quotes and invoices are stored in your browser's `localStorage`. Nothing is sent to a server.
- Keep exported client JSON and PDF files in `clients/`. That folder is in `.gitignore`, so client details never reach the repository.
- Browser storage is local to that browser and profile. Clearing site data removes your quotes, so use **Export JSON** to keep backups of important ones.
- The only external request is for Google Fonts (Cormorant Garamond and Inter). Without an internet connection, the app falls back to system fonts.

## Project structure

```
.
├── index.html     # App shell: toolbar, editor panel, preview container
├── styles.css     # Editor UI, proposal design and print (A4) styles
├── app.js         # Editor schema, rendering, storage, import/export, print
├── template.js    # Default content for new quotes and invoices
└── docs/
    └── screenshot.png
```

### How it works

- **`DOC_TYPES`** in `app.js` links each document type to its editor schema, template and preview renderer. There are two schemas, `QUOTE_SCHEMA` and `INVOICE_SCHEMA`.
- Each schema declares the editor sections and their fields. There are four kinds: `object`, `list`, `text` and `lines`. To add a field to the editor, add an entry there. It's then rendered and bound automatically.
- **`renderPreview()`** builds the document from the current state using `renderQuotation()` or `renderInvoice()`. Empty sections are skipped and section numbers adjust automatically.
- **State** is a single plain object per quote. It's saved to `localStorage` with a short debounce after each change.

## Browser support

The app works in current Chrome, Edge, Firefox and Safari. For PDF export, Chromium-based browsers give the most faithful page breaks.
