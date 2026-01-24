# face-search-explainer-django

Notes while building a Django template tags for people new to reverse image and face search.

## Why this page

A plain explanation of what a face search can and cannot tell you, with a tool built in.

## What I did

`{% face_search_widget %}` and `{% ai_detector_widget %}` render the snippets using `settings.FACESEEK_REF`. The HTML builder is plain Python so it is tested without a Django project.

## Embed code used

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Run it

- Copy `faceseek_widgets/` into your project and add it to `INSTALLED_APPS`.
- Set `FACESEEK_REF = "YOURCODE"` in settings.
- `{% load faceseek_widgets %}` in a template.

```bash
pytest
```

## Things I ran into

- The tags return marked-safe HTML; the referral code is cleaned first so that stays safe.
- With a CSP middleware, allow https://www.faceseek.online for scripts.

## Next

- Class-based view example
- Admin-editable referral code
- Wagtail block

## Related

Everything here runs locally; if you want a hosted search API instead, start at https://www.faceseek.online/resources#api.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

MIT
