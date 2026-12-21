# Bill check

A single-file browser prototype that reads the text of a bill, pulls out the provider, amount, due date and renewal date, and compares the price with placeholder market benchmarks to estimate a yearly saving.

Built as a demo for an internship application to Sugar (Sugar Concierge: finding savings across bills and debts).

## What it does

- Reads pasted bill text for electricity, broadband, mobile, car/home/contents insurance and credit cards
- Extracts provider, amount, usage or rate, due date and contract renewal date, and shows which fields it could not find
- Estimates a yearly saving against benchmark prices
- Flags upcoming renewals, deals that have ended, costly monthly instalments and minimum-payment credit card debt
- Keeps a running total of savings across bills under review

Everything runs in the browser. There is no backend and nothing is uploaded. The sample bills use made-up companies, and the benchmark prices are illustrative placeholders, not live market data.

## Run it

Open `index.html` in a browser. No build step.

## How a real version would work

1. Read: a read-only email connection finds bills, statements and renewal notices, with the user's consent.
2. Extract: rules for common layouts, a language model for messy ones, with each field shown next to its source line.
3. Compare: live provider and comparison data in place of the placeholder benchmarks.
4. Act: a person approves each switch or renegotiation before anything is sent.

## Layout

- `index.html` holds the page. The parsing logic is in `<script id="core">` and has no DOM access, so it can be tested in Node.

Author: Parashar (github.com/BeepCODE17)
