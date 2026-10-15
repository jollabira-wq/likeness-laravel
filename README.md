# likeness-laravel (Laravel package)

Fake giveaways and scam DMs use creators' faces. Check regularly where yours is used.

| | |
|---|---|
| Kind | Laravel package |
| Widgets | Face search widget |
| Audience | influencers and their managers |
| Referral code | `YOURCODE` placeholder |
| License | MIT |

## Setup

1. `composer require` this package (or add it as a path repository).
2. Set `FACESEEK_REF` in `.env`.
3. Use the directive in a Blade view.

```bash
# resources/views/example.blade.php shows both directives
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Behaviour

A service provider registers two Blade directives, `@faceSearchWidget` and `@aiDetectorWidget`. The referral code comes from config (`FACESEEK_REF`).

## Limits

- Auto-discovery reads `composer.json`; run `composer dump-autoload` after adding the package.
- Remember to cache config after changing `FACESEEK_REF` in production.

## Links

- Hosted option: FaceSeek has a developer API, documented at https://www.faceseek.online/resources#api.
- Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).
