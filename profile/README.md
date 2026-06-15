# Archonum

**Browser automation that runs where users actually browse.**

Cloud bots get caught. The IP says datacenter, the proxy says one country, the fingerprint says headless Chrome — and modern bot defenses read all three in milliseconds. No amount of patching closes that gap, because the signals are coming from the wrong machine.

Archonum runs your scripts on **real Android smartphones** on **real consumer networks**. Chrome executes on the same device that owns the IP — so TLS, GPU, sensors, battery, and fingerprint all trace back to one authentic source. Not emulated. Not spoofed. Genuinely human, because it genuinely is.

## Why it works

- **250,000+ real devices** across **175+ countries** — pick where your traffic comes from
- **Genuine mobile execution** — not emulation, not a patched headless browser
- **Passes the hard ones** — reCAPTCHA v3, Cloudflare, Arkose, DataDome, and friends
- **Zero fingerprint engineering** — nothing to patch, because nothing is fake
- **No SDK, no rewrite** — point your existing script at our endpoint and go

## Works with your stack

Playwright, Puppeteer — connect over the Chrome DevTools Protocol or route plain HTTP through a per-country proxy. Your code doesn't change; only the destination does.

```python
# Connect Playwright to a remote browser on a real device
browser = playwright.chromium.connect_over_cdp(ARCHONUM_CDP_URL)
page = browser.new_page()
page.goto("https://example.com")
```

## Get started

Small, self-contained examples for CDP and proxy use, in both Python and Node.js:

👉 **[github.com/Archonum/archonum-examples](https://github.com/Archonum/archonum-examples)**

## Learn more

**[archonum.com](https://archonum.com)** — docs, pricing, and the full story.

---

Built for AI agents, price intelligence, and mobile-first data extraction — anywhere the request has to look like it came from a person, because it did.
