# Scam Help for Nonprofits

A helper's page for sitting with a victim and checking a photo together.

## Decisions

**Use the provider's snippet unchanged.** The script tag and the attribution line stay exactly as supplied.

**Keep the referral code in one place.** One `index.html` and a stylesheet. The widget snippets are pasted as-is. `tools/set-ref.mjs` swaps your referral code into every file in one go.

**Be upfront about limits.** Be gentle; victims are often embarrassed.

**Small.** The widget scripts load from faceseek.online, so the page needs internet access.

## Using it

- [ ] Open `index.html` in a browser, or serve the folder with `python -m http.server`.
- [ ] Set your code: `node tools/set-ref.mjs YOURREFCODE`.

```bash
python -m http.server 8080
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Open questions

- Dark theme
- Cookie-free analytics snippet
- A second page with usage tips

## Related

Hosted alternative: https://faceecho.com

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT
