# experius/module-pagenotfound

Magento 2 module **Experius_PageNotFound** that logs storefront 404 (no-route) requests, surfaces them in the Magento admin, and lets merchants configure redirects (301) or a 410 Gone response. Hit counts, last visited date, and store view are stored so teams can prioritize fixes. Redirect lists can be imported for migrations or bulk cleanup.

## Why use this module?

1. Reports 404s from your own storefront traffic, not only from external crawlers such as Google Search Console.
2. Store owners can review hits and set redirects without developer involvement.
3. Supports importing a redirect list when migrating to Magento 2 or consolidating URLs.

For step-by-step admin usage (including screenshots), see [MANUAL.md](MANUAL.md).

## Requirements

| Requirement | Source |
|-------------|--------|
| Magento 2 with **Magento_ImportExport** (module load sequence) | `etc/module.xml` |
| PHP / Magento versions | Not declared in `composer.json` (`require` is empty) |

**Composer package name:** `experius/module-pagenotfound`  
**Magento module name:** `Experius_PageNotFound`

## Installation

```bash
composer require experius/module-pagenotfound
bin/magento module:enable Experius_PageNotFound
bin/magento setup:upgrade
bin/magento cache:flush
```

## Configuration

**Admin path:** Stores → Settings → Configuration → **Advanced** → **404 Reports**

Configuration is available at **default**, **website**, and **store** scope unless noted otherwise.

### General (`pagenotfound/general`)

| Config path | Admin label | Type | Default (`etc/config.xml`) |
|-------------|-------------|------|----------------------------|
| `pagenotfound/general/enabled` | Enabled | Yes/No | `1` (Yes) |
| `pagenotfound/general/included_params_from_url` | Included Params in From Url | Text | *(empty)* — comment: comma separated, e.g. `language,p,id` |
| `pagenotfound/general/included_params_redirect` | Included Params in To Url | Text | *(empty)* — comment: comma separated, e.g. `language,p,id` |
| `pagenotfound/general/exclude_list` | Exclude List | Textarea | Comma-separated substring exclusions (see `etc/config.xml` for the full default list, e.g. `wp-content`, `robots.txt`, `admin`, …) |

When logging is enabled, URLs whose path contains any exclude-list entry are not saved.

### Cron / cleanup (`pagenotfound/cron_config`)

| Config path | Admin label | Type | Default |
|-------------|-------------|------|---------|
| `pagenotfound/cron_config/is_cron_enabled` | Enable cronjob | Yes/No | `0` (No) — comment: cron job runs once per day |
| `pagenotfound/cron_config/days_to_clean` | Days you want to save the 404 url's | Text | `90` |
| `pagenotfound/cron_config/delete_not_empty_redirect` | delete not empty redirect | Yes/No | `0` (No) — comment: delete rows with filled “redirect to” |

## Features and usage

### Automatic 404 logging

On the storefront **no-route** action, the module (when enabled):

- Disables full-page cache for that request.
- Builds the “from” URL from the current URL, keeping only query parameters listed in **Included Params in From Url**.
- Skips logging if the URL matches the **Exclude List**.
- Creates or updates a row in `experius_page_not_found`: increments **404 Count** when no redirect is set, updates **Last Visited**, and stores **store_id**.

Observers are registered for:

- `controller_action_predispatch_cms_noroute_index`
- `controller_action_predispatch_experius_contentpage_noroute_index` (when **Experius ContentPage** handles no-route)

### Redirects and 410 Gone

If a row has a **Redirect To** (`to_url`) value:

- The next visit issues a **301** redirect to that URL, appending query parameters allowed by **Included Params in To Url**.
- **Redirect Count** (`count_redirect`) is incremented.
- If **Redirect To** is exactly `410`, the request is forwarded to the storefront **410 Gone** page (`experius_pagenotfound` / `response` / `gone`, HTTP 410).

### Admin: 404 Reports

**Menu:** System → Tools → **404 Reports**  
**ACL:** `Experius_PageNotFound::page_not_found_view` (and save / delete / update resources for actions)

The grid shows: **ID**, **404 Url**, **Redirect To**, **Store view**, **404 Count**, **Redirect Count**, **Last Visited**, and row actions. Use **Add new Redirect** to create or edit **404 Url** and **Redirect To** (full URLs).

Mass delete is available from the grid.

### Import redirects

#### CLI (CSV)

1. Create a CSV named `pagenotfound.csv` with two columns and **no header row**: from URL, then to URL.
2. Use full URLs including `https://`.
3. Use semicolon (`;`) as the delimiter.
4. Place the file on the server (default path: `var/import/pagenotfound.csv`) or pass a custom path with `--file` / `-f`.

```bash
bin/magento experius_pagenotfound:import
```

| Option | Short | Description |
|--------|-------|-------------|
| `--file` | `-f` | Path to CSV file (default: `var/pagenotfound.csv`) |
| `--from_url_replace_with` | `-fr` | Replace domain on “from” URLs with this value |
| `--to_url_replace_with` | `-to` | Replace domain on “to” URLs with this value |
| `--dry_run` | `-d` | Dry run (outputs up to 10 converted rows in a table) |

Store view on import is inferred by matching the from URL against store base URLs.

#### Magento Import (admin)

**System → Data Transfer → Import** — entity **PageNotFound Redirect Import** (`pagenotfound`).

Valid columns: `page_not_found_id`, `from_url`, `to_url`. Supports standard Import behaviors (append, replace, delete) via `Experius\PageNotFound\Model\Import\Redirects`.

## CLI commands

| Command | Description |
|---------|-------------|
| `bin/magento experius_pagenotfound:import` | Import redirects from CSV (see above). |
| `bin/magento experius_pagenotfound:clean` | Delete old 404 report rows. With `--days`, deletes records whose `last_visited` is older than that many days. Without `--days`, uses **Days you want to save the 404 url's** from configuration. Unless **delete not empty redirect** is Yes, only rows with an empty **Redirect To** are deleted. |

## Cron jobs

| Job name | Schedule | Class | Behavior |
|----------|----------|-------|----------|
| `experius_pagenotfound_clean` | `0 3 * * *` (daily at 03:00) | `Experius\PageNotFound\Cron\Clean` | Runs cleanup only when **Enable cronjob** is Yes; otherwise logs that cron is disabled. Uses the same cleanup rules as the `experius_pagenotfound:clean` command (configurable retention and optional deletion of rows with redirects). |

## Events

| Event | Observer |
|-------|----------|
| `controller_action_predispatch_cms_noroute_index` | `Experius\PageNotFound\Observer\Controller\ActionPredispatch` |
| `controller_action_predispatch_experius_contentpage_noroute_index` | `Experius\PageNotFound\Observer\Controller\ActionPredispatch` |

## Plugins

None declared in this module’s `etc/**/*.xml` configuration.

## Preferences (DI)

| Interface | Implementation |
|-----------|----------------|
| `Experius\PageNotFound\Api\PageNotFoundRepositoryInterface` | `Experius\PageNotFound\Model\PageNotFoundRepository` |
| `Experius\PageNotFound\Api\Data\PageNotFoundInterface` | `Experius\PageNotFound\Model\PageNotFound` |
| `Experius\PageNotFound\Api\Data\PageNotFoundSearchResultsInterface` | `Magento\Framework\Api\SearchResults` |

There is no `webapi.xml`; REST/GraphQL endpoints are not defined in this package. Repository APIs are for PHP/internal use. GraphQL-related extension points are described in [CHANGELOG.md](CHANGELOG.md) for separate modules.

## Database

Table: **`experius_page_not_found`**

| Column | Description |
|--------|-------------|
| `page_not_found_id` | Primary key |
| `from_url` | Logged or expected 404 URL (varchar 520, indexed) |
| `to_url` | Redirect target URL (text), or `410` for Gone |
| `count` | 404 hit count |
| `count_redirect` | Redirect hit count |
| `last_visited` | Date of last visit |
| `store_id` | Store ID |

Schema is declared in `etc/db_schema.xml`.

## Uninstall

```bash
bin/magento module:disable Experius_PageNotFound
composer remove experius/module-pagenotfound
bin/magento setup:upgrade
bin/magento cache:flush
```

This module does not ship an `Uninstall` class or data removal script; remove or archive table `experius_page_not_found` manually if required.

## Changelog

Release history: [CHANGELOG.md](CHANGELOG.md).