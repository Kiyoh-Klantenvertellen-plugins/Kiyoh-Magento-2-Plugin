# Changelog

## 1.5.3 - 2026-11-21

### Changed

- Default invitation type is **Shop Reviews Only** (`shop_only`). Shop + Product and Product Only remain available in admin; merchants who already saved a type keep their setting. New installs and store views that never saved the setting use shop-only invites so accounts without the product reviews package are not sent product invites.

### Added

- Per-order invitation ledger (`kiyoh_reviews_order_invite`) so each order gets at most one invite when it first enters the configured trigger status. Failed API sends are recorded and retried by cron `kiyoh_reviews_retry_failed_invitations` (up to three attempts with backoff).
- Optional product-page schema.org `Product` JSON-LD with Kiyoh `aggregateRating` (admin toggle per store view, default off; standalone output mode). Ratings are loaded server-side and cached for 12 hours via `GET /v1/publication/product/review/external`.
- Data patch on `setup:upgrade` marks existing orders already in a trigger status as invited, so upgrades do not send duplicate invites on the next order save.

### Security

- Order observer logs mask customer email addresses.

## 1.5.1 - 2026-10-28

### Changed

- The default **Kiyoh Mobile URL(s)** value is `https://kiyoh-mobile.com,https://kiyohmobileui-staging.up.railway.app`. Health reports go to production and staging. A failure on one host is logged for that host and does not stop the push to the other. Production currently returns HTTP 404 on `/api/integrations/health`; that response is logged on its own and staging is still reported. A store view that saved the previous default (`https://kiyoh-mobile.com`) is updated to the new default on `setup:upgrade`. Any other saved list is left unchanged.

## 1.5.0 - 2026-10-24

### Security

- TLS certificate and hostname verification is on for every outbound call in `ApiService`, including legacy credential checks. `CURLOPT_SSL_VERIFYPEER` is no longer disabled.

### Added

- Kiyoh-Connect sign-in for public client `kiyoh-magento2` (Kiyoh-Connect 1.2 per-shop return addresses). Admin config has **Connect with Kiyoh / Klantenvertellen**, **Test connection**, and **Disconnect**. The return address is `https://{shop-host}/kiyoh/oauth/callback`. `POST /shops/register` needs no shared key and returns a one-time shop credential, stored encrypted. Code exchange uses PKCE S256, the exact redirect URI, and that shop credential. The manual Location ID and API token remain a fallback for existing installs. No merchant HMAC key or client secret is required or embedded.

### Changed

- `kiyoh:test-api` receives `OrderInterfaceFactory` through its constructor. It no longer calls `ObjectManager::getInstance()`.

### Fixed

- PHP 8.4 `setup:upgrade` guard. Implicitly nullable parameters (`string $name = null`) are a compile-time deprecation, and Magento developer mode turns that into an exception while loading console commands. Those signatures were corrected in 1.3.0. `php bin/lint-php84.php` (and the PHPUnit suite) now fails if that pattern, or another PHP 8.4 deprecation this lint knows about, comes back. Packagist was still serving 1.2.0, which has the bug; see the README install note.

## 1.4.0 - 2026-10-23

### Added

- Kiyoh Mobile integration health (Jira KP-87). For each store view with a Location ID and API token, the module POSTs to `{url}/api/integrations/health` on every comma-separated **Kiyoh Mobile URL(s)** value (default `https://kiyoh-mobile.com`). The body uses `platform` `magento2`, `shopId` from the store base host, and `pluginVersion`, with connection, invite, product sync (up to 500 product codes), webhook, and widget groups. Reports go out on config save, invitation sent or failed, and product sync, plus a daily cron. Unchanged payloads are sent again once the last accepted report is 24 hours old. Calls use a 2 second timeout, wait out HTTP 429, and leave order processing running when the health endpoint is slow or unavailable.

## 1.3.0 - 2026-10-21

### Fixed

- PHP 8.4 / Magento 2.4.9 fatal error on boot. Magento 2.4.9 requires `symfony/console` ^7.4, whose `Command::execute()` declares `: int`. Four commands overrode `execute()` without that return type, so `bin/magento` aborted while loading the command list. `configure()` on those same commands now declares `: void` as well, which Symfony Console 8 requires. Fixes GitHub issue #2 (Jira KP-5).
- PHP 8.4 deprecation for implicitly nullable parameters. Nullable arguments are now explicit (`?string`, `?callable`, and the nullable resource arguments on the credentials backend model).

### Changed

- Minimum PHP version is 8.2 (`composer.json` `php: >=8.2.0`). PHP 8.1 and older are end-of-life and are affected by PHP CGI argument-injection issues (php2shell). Magento 2.4.6 is the oldest release that officially supports PHP 8.2.

## 1.2.0 - 2026-09-30

- Module version recorded in `etc/module.xml` and the README. See git history for the multistore sync fixes included in that release.
