# Dukaan Reply Kit

A single-page reply library for a Daraz / Facebook / OLX seller. It holds the
answers you send over and over — price, stock, COD, warranty, tracking — with
the changing parts as fill-in blanks, so a reply takes two taps instead of
retyping the same sentence for the hundredth time.

It is copy-paste, not an integration. That is deliberate: Daraz has no public
chat API and OLX has none at all, so anything that types into those chats for
you means a bot logging in as you, which puts the seller account at risk. This
works everywhere without that risk.

## Live version

https://claude.ai/code/artifact/1b132f6e-141b-4baf-83ab-fe3f79555c43

Open it on the phone you use for seller chat and add it to the home screen.
Edits saved from that page sync to every device that opens the link.

## What is in it

- **33 seed replies** across five groups: price & stock, delivery & COD,
  originality & returns, orders & follow-up, openers & closers.
- **Three languages per reply** — Roman Urdu (the default), English, and Urdu
  in Nastaliq script. Switch with the toggle; the choice is remembered.
- **Fill-in blanks.** `{price}`, `{product}`, `{days}`, `{city}` and so on
  become input boxes when you open a reply. Anything left blank stays visible
  as `{price}` in the copied text and the button reads "Copy anyway", so a
  half-finished message can never be pasted looking complete.
- **Sticky values.** `{city}`, `{days}`, `{fee}`, `{warranty}`, `{address}` and
  `{time}` are prefilled from last time. Prices, product names, quantities and
  tracking numbers always start blank — prefilling those would eventually quote
  one customer the previous customer's price.
- **Search keywords.** Each reply carries the words a seller actually types —
  `cod`, `asli`, `thok`, `kitna`, `wapsi`, `easypaisa` — not just the words in
  the message itself.
- **Most used** floats your top five replies to the top as you use them.
- **Editing in the page.** Add, edit and delete replies, then "Save library"
  publishes a new version that every device picks up.

## How the data works

The whole library lives in one JSON block in `index.html`:

```html
<script type="application/json" id="library">{"savedAt":0,"items":[ ... ]}</script>
```

Each item is `{id, cat, title, tags, en, roman, ur}`. On save, the page takes
the source it captured at load, swaps that one block for the current library,
and republishes itself through the artifact runtime. Nothing else in the
document is rewritten, and the live DOM is never serialised.

Usage counts, remembered slot values, the language choice, and any unsaved
draft are kept in `localStorage` on each device — they are conveniences, not
shared state, and every read is wrapped so private-browsing mode cannot break
the page.

## Editing the seed replies in git

Edit the JSON block directly in `index.html`. Keep the placeholders identical
across `en`, `roman` and `ur` for a given reply, or the fill-in boxes will
differ depending on the language selected. This check catches it:

```bash
node -e '
const src = require("fs").readFileSync("reply-kit/index.html", "utf8");
const data = JSON.parse(src.match(/id="library">([\s\S]*?)<\/script>/)[1]);
const slots = t => [...new Set([...t.matchAll(/\{([a-z_]+)\}/g)].map(x => x[1]))].sort().join(",");
for (const it of data.items)
  if (slots(it.en) !== slots(it.roman) || slots(it.en) !== slots(it.ur))
    console.error("placeholder mismatch:", it.id);
console.log(data.items.length + " replies checked");
'
```

## Running it locally

No build step and no dependencies — it is one HTML file.

```bash
npx http-server reply-kit -p 8080
```

Saving to the shared library only works in the published version; opened as a
local file the page says so and keeps edits on that device.
