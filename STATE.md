# State
Updated: December 31, 2026 by Claude

## Now
- 1.0.3 is released. It adds the shared PHP guard (`php-guard.php`), which turns the plugin off with a notice on PHP older than 8.1. It also moves to @wordpress/scripts 38 with an identical `build/`. 1.0.0 went to 181 sites on November 18 and 19, 2026, replacing mai-performance-images. Spec `docs/specs/2026-11-17-lazy-embeds.md`, plan `docs/plans/2026-11-17-lazy-embeds.md`, runbook `docs/runbooks/2026-11-17-swap-to-mai-performance-media.md`.
- December 8, 2026, fleet "current and consistent" pass on develop:
  - @wordpress/scripts 30 to 37, Playwright 1.65.2, webpack-cli removed (unused). Rebuilt: same file list, same script dependencies.
  - package-lock.json is tracked now. It was gitignored here, unlike every other fleet plugin.
  - PHPStan level 5, `composer stan`, baseline of 4 errors, `.github/workflows/phpstan.yml` from the guard template.
  - `config.platform.php` is 8.1 in `composer.json` and `tests/composer.json`, matching Requires PHP.
  - Fleet `.distignore` and `.gitattributes`.
- December 8, 2026, WordPress 7.2 is out. The suite now runs on it: roots/wordpress-no-content 7.2 in `tests/composer.lock` (wp-phpunit stays 7.1.5, the newest published). All 172 tests passed with no changes. php-stubs/wordpress-stubs has no 7.2 release yet (newest v7.1.2).
- Instagram, X, TikTok and Pinterest embed scripts load as their first embed nears the screen (`classes/class-embed-loading.php`, `assets/js/lazy-embeds.js`). Filter `mai_performance_media_lazy_embeds` turns it off.
- Kept on purpose from the old plugin: `data-mpi-loading`, the `?mpi=` cache-buster, the `imgLoading` block attribute, the `image_loading` and `image_loading_count` settings, and every `field_63f9...` ACF key.

## Next
- Sites left out on purpose: non-Mai themes, sites with LiteSpeed Cache or Autoptimize lazy load, and full WP Rocket removal across the fleet (a separate job).
- Check one TikTok post in a real browser once TikTok's embeds work again (TODO.md).
- Update the outside references, runbook step 6.
- Compare real-user CLS and LCP on two embed-heavy sites, especially X-heavy posts.
- Remove the `mai_publisher_html` late pass once https://github.com/bizbudding/mai-publisher/issues/62 lands.

## Blocked / waiting on
- Nothing.

## Verify
- PHP tests: `composer test-setup` then `composer test` (172 tests on WordPress 7.2, December 8, PHP 8.2 and 8.4). Test database `mai_performance_media_tests`, MySQL root at 127.0.0.1. Run them in a throwaway copy so the committed `vendor/` stays prod-only.
- `composer stan` after a dev install, in a throwaway copy.
- `npm ci && npm run build`, then `git diff --stat -- build`.
- `npm run check:embeds -- --block <hosts.json> <url>...` with a `?mpi=<random>` query: exit 0, every embed rendered, `scriptsAtLoad` 0 on posts with no embed in the first screen.
- Fetch a page with `curl -skL` plus `?mpi=<random>` to skip page caches. Expect `id="mai-performance-media-lazy-embeds"` on a page with embeds and exactly one `fetchpriority="high"`.

## Gotchas
- `npm run test:unit` fails: wp-scripts 37 runs Vitest there and wants it installed. There are no JS tests, so nothing was added.
- `npx wp-scripts lint-js src` reports 34 errors: 29 prettier ones that were already there on wp-scripts 30, plus 5 import errors because the `@wordpress/*` packages the source imports are not installed (they load from WordPress at runtime).
- A headless check on December 8 found the Image Loading control in the inspector for Cover and Media & Text but not for Image. The old build gave the same result, so it is not from wp-scripts 37. Worth a look by hand.
- Parallel `mai-sites run` WP-CLI commands hit database connection errors on one shared server. Run one site at a time.
- An install the swap missed gets no warning: the updater only offers an update to a main file with the installed name, so an old install stays on 0.9.1.
- The image walk keeps at most 8 logos or small images waiting for a slot below them, because the tag processor allows 10 bookmarks.
