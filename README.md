# vue-seller-check (Vue 3 component)

Profile photos on classifieds are often stolen. A quick check takes a minute.

## Decisions

**Use the provider's snippet unchanged.** The script tag and the attribution line stay exactly as supplied.

**Keep the referral code in one place.** `FaceSeekWidget.vue` uses `<script setup>`, mounts the script tag in `onMounted`, re-mounts when props change and clears the container on unmount.

**Be upfront about limits.** Use the marketplace's protected payment option.

**Small.** With SSR (Nuxt) wrap the component in `<ClientOnly>`.

## Using it

- [ ] `npm install`
- [ ] Copy `.env.example` to `.env` and set `VITE_FACESEEK_REF`.
- [ ] `npm run dev`

```bash
npm run dev
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Open questions

- Nuxt module wrapper
- Slot for the caption
- Unit tests with Vitest

## Related

Want to see what a face-search demo looks like first? There is a FaceOnLive Space at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

MIT
