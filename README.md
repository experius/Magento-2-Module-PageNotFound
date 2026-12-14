![404 Reports](docs/images/banner.svg)

# experius/module-pagenotfound

Magento 2 module **Experius_PageNotFound** that logs storefront 404 (no-route) requests, surfaces them in the Magento admin, and lets merchants configure redirects (301) or a 410 Gone response. Hit counts, last visited date, and store view are stored so teams can prioritize fixes. Redirect lists can be imported for migrations or bulk cleanup.

## Business value / Commercial overview

### Problem and audience

Shoppers still hit URLs that no longer exist—after catalog changes, CMS updates, migrations, or campaign links. Those requests often show a generic 404. Merchants and content teams need a **single place inside Magento** to see which URLs fail, how often, and in which store view, then fix them with redirects without waiting for a developer-only workflow.

This module is aimed at:

| Audience | How they benefit |
|----------|------------------|
| **Merchants and shop owners** (B2C or B2B) | Visibility into real 404 traffic on the storefront, sorted by hit count and last visit. |
| **Admin users / content editors** | Manage redirects from **System → Tools → 404 Reports** and **Stores → Configuration → 404 Reports**. |
| **Developers and agencies** | Bulk import via CLI or Magento Import, cron cleanup, and configurable URL/param behavior. |

End **customers** do not see reporting; they only experience the normal 404 flow, a **301 redirect**, or a **410 Gone** page when a redirect rule applies.

### Key benefits (from shipped behavior)

- **Captures 404s on no-route** when logging is enabled—not limited to external SEO tools.
- **Prioritization**: grid columns **404 Count**, **Redirect Count**, **Last Visited**, and **Store view** filter.
- **Self-service fixes**: set **Redirect To** for permanent redirects, or `410` for permanently removed content.
- **Migration support**: CSV CLI import and admin **PageNotFound Redirect Import** entity.
- **Noise reduction**: default **Exclude List** skips common bot/scanner paths (WordPress paths, `robots.txt`, `admin`, etc.).
- **Retention control**: optional daily cron and manual CLI cleanup of old rows.

### Example scenarios

1. **After a category restructure** — High **404 Count** rows show old product or category URLs; merchant adds **Redirect To** URLs to the replacement pages.
2. **Before go-live migration** — Agency runs `experius_pagenotfound:import` with a CSV of legacy `from` → `to` URLs (semicolon-separated, full URLs).
3. **Retired landing page** — Editor sets **Redirect To** to `410` so visitors get an explicit Gone response instead of an open-ended 404.
4. **Multi-store** — Same path logged per **store_id**; grid filter by store view clarifies which site needs attention.
5. **Ongoing hygiene** — Enable **Enable cronjob** to purge rows older than **Days you want to save the 404 url's** (default 90).

### Where it appears

| Surface | Who | What they see |
|---------|-----|----------------|
| **Storefront** | Customer | Standard CMS no-route until a row has **Redirect To** → then 301 redirect, or 410 page at `experius_pagenotfound/response/gone`. |
| **Admin** | Users with ACL | **404 Reports** grid and form; **Configuration → Advanced → 404 Reports**; **Import** entity **PageNotFound Redirect Import**. |
| **CLI** | Developer / DevOps | `experius_pagenotfound:import`, `experius_pagenotfound:clean`. |

### Related dependencies and Experius modules

| Dependency | Required? | Role |
|------------|-----------|------|
| **Magento_ImportExport** | Yes (module sequence in `etc/module.xml`) | Admin import entity registration. |
| **Experius ContentPage** | No | Optional: extra event `controller_action_predispatch_experius_contentpage_noroute_index` uses the same 404 logger when ContentPage handles no-route. |
| **Separate GraphQL package** | No | This repo has no `webapi.xml` or GraphQL schema; CHANGELOG mentions extension in other modules (e.g. `pagenotfoundgraphql`). |

No other Experius modules are required for core operation.

### Limitations — what this module does **not** do

- Does **not** register Magento **URL rewrites**; redirects run in the no-route observer via `Location` header (301) or forward to the 410 action.
- Does **not** log every possible HTTP 404 site-wide—only **no-route predispatch** events wired in `etc/frontend/events.xml`.
- Does **not** expose **REST or GraphQL Web API** in this package (`webapi.xml` absent).
- Does **not** ship **Hyvä**- or **Luma**-specific themes; the 410 page uses standard `view/frontend` layout (`1column`) and a `.phtml` template.
- Does **not** remove database tables on uninstall (no `Uninstall` script).
- Does **not** define an ACL resource for configuration in `etc/acl.xml` although `system.xml` references `Experius_PageNotFound::config_experius_pagenotfound` (configuration access may depend on broader admin roles).
- Admin grid **inline edit** for URLs is **disabled** in UI component XML (editor config commented out).
- **Redirect To** value `410` is a literal string trigger, not a URL.

For screenshots and walkthroughs (admin grid, manual redirect steps), see **[MANUAL.md](MANUAL.md)** (English and Dutch sections).

## Why use this module?

1. Reports 404s from your own storefront traffic, not only from external crawlers such as Google Search Console.
2. Store owners can review hits and set redirects without developer involvement.
3. Supports importing a redirect list when migrating to Magento 2 or consolidating URLs.

## Requirements

| Requirement | Source |
|-------------|--------|
| Magento 2 with **Magento_ImportExport** (module load sequence) | `etc/module.xml` |
| PHP / Magento versions | Not declared in `composer.json` (`require` is empty) |

**Composer package name:** `experius/module-pagenotfound`  
**Magento module name:** `Experius_PageNotFound`  
**Declared setup version (legacy):** `1.0.2` in `etc/module.xml` (schema maintained via `etc/db_schema.xml`)

### Compatibility notes

| Topic | Determination from code |
|-------|-------------------------|
| **PHP version** | Not constrained in `composer.json`. CHANGELOG references PHP 7 compatibility and PHP 8.2 dynamic property fixes in past releases—verify against your Magento core requirement. |
| **Magento edition** | Standard Magento 2 module layout; depends on `Magento_ImportExport`, CMS no-route, admin UI components, cron, ImportExport. |
| **Hyvä vs Luma** | No Hyvä-specific module or Alpine/ Tailwind assets. Storefront 410 page uses core layout/block/template only; theme parent (Luma, Hyvä, or other) supplies global chrome. |
| **Full-page cache** | Observer disables FPC for `full_page` on no-route handling; 301 redirects use `header()` + `exit()` (documented in code for FPC compatibility). |

## Installation

```bash
composer require experius/module-pagenotfound
bin/magento module:enable Experius_PageNotFound
bin/magento setup:upgrade
bin/magento cache:flush
```

## Configuration

**Admin path:** Stores → Settings → Configuration → **Advanced** → **404 Reports**

**Section ID:** `pagenotfound` — scopes: **Default**, **Website**, and **Store** (`showInDefault`, `showInWebsite`, `showInStore` on section and groups).

**Config form ACL (declared in `system.xml`):** `Experius_PageNotFound::config_experius_pagenotfound` (not listed in `etc/acl.xml`).

### General group (`pagenotfound/general`)

| Config path | Admin label | Type | Scope | Default |
|-------------|-------------|------|-------|---------|
| `pagenotfound/general/enabled` | Enabled | Yes/No | Default, Website, Store | `1` |
| `pagenotfound/general/included_params_from_url` | Included Params in From Url | Text | Default, Website, Store | *(empty)* — comment: comma separated, e.g. `language,p,id` |
| `pagenotfound/general/included_params_redirect` | Included Params in To Url | Text | Default, Website, Store | *(empty)* — comment: comma separated, e.g. `language,p,id` |
| `pagenotfound/general/exclude_list` | Exclude List | Textarea | Default, Website, Store | See default list below |

**Default `exclude_list` value** (`etc/config.xml`):

`wp-content,wp-admin,.htaccess,robots.txt,favicon.ico,apple-touch-icon,sitemap.xml,wp-json,wp-includes,wp-config.php,license.txt,admin,phpmyadmin,backup,backups,old,test,tmp,temp,index.html,index.php`

**Runtime behavior:**

- `enabled` is read at **store** scope (`Settings::isEnabled()`).
- `included_params_*` and `exclude_list` are read at **store** scope.
- If the URL path contains any exclude-list substring, the URL is not logged.

### Cron / cleanup group (`pagenotfound/cron_config`)

Admin group label: **config** (lowercase in `system.xml`).

| Config path | Admin label | Type | Scope | Default |
|-------------|-------------|------|-------|---------|
| `pagenotfound/cron_config/is_cron_enabled` | Enable cronjob | Yes/No | Default, Website, Store | `0` — comment: cronjob runs once per day |
| `pagenotfound/cron_config/days_to_clean` | Days you want to save the 404 url's | Text | Default, Website, Store | `90` |
| `pagenotfound/cron_config/delete_not_empty_redirect` | delete not empty redirect | Yes/No | Default, Website, Store | `0` — comment: delete rows with filled “redirect to” |

Cron-related settings are read via `scopeConfig` without store scope in `Settings` (global/default configuration level as implemented).

## Features and usage

### Automatic 404 logging

On storefront **no-route** predispatch (when **Enabled** is Yes):

1. Full-page cache type `full_page` is disabled for the request.
2. Current URL is normalized; only query params listed in **Included Params in From Url** are kept.
3. Exclude list is applied.
4. Row in `experius_page_not_found` is created or updated: **count** incremented when **to_url** is empty; **last_visited** set to today; **store_id** from current store.

### Redirects and 410 Gone

When **to_url** is set on a matching **from_url**:

- **301** — `Location` header + `exit()`; allowed query params appended per **Included Params in To Url**.
- **count_redirect** incremented.
- **410** — if **to_url** equals the literal `410`, forward to `experius_pagenotfound` / `response` / `gone` (HTTP 410, title “410 Gone”, body class `410`, main title “Whoops, our bad...”).

### Admin: 404 Reports

| Item | Value |
|------|--------|
| **Menu** | System → Tools → **404 Reports** (`Experius::page_not_found`) |
| **Route (admin)** | `experius_pagenotfound` → `pagenotfound/*` |
| **List ACL** | `Experius_PageNotFound::page_not_found_view` (base `ADMIN_RESOURCE` on grid controllers) |

**Admin controllers** (`Controller/Adminhtml/Pagenotfound/`):

| Action | Purpose |
|--------|---------|
| `index` | Grid |
| `new` / `edit` | Create / edit redirect form |
| `save` | Persist form |
| `delete` | Delete one row |
| `massDelete` | Mass delete selected grid rows |
| `inlineEdit` | Inline grid edit endpoint (grid inline editor UI is commented out) |

**UI components:**

- Grid: `experius_page_not_found_index` — columns: **ID**, **404 Url** (link), **Redirect To** (link), **Store view**, **404 Count**, **Redirect Count**, **Last Visited**, **Actions** (Edit, Delete). Toolbar: filters, bookmarks, mass **Delete items**, paging. Button: **Add new Redirect**.
- Form: `experius_page_not_found_form` — fields **404 Url** (`from_url`), **Redirect To** (`to_url`).

**Admin layout handles** (`view/adminhtml/layout/`):

| Handle | UI component |
|--------|----------------|
| `experius_pagenotfound_pagenotfound_index` | `experius_page_not_found_index` |
| `experius_pagenotfound_pagenotfound_edit` | `experius_page_not_found_form` |
| `experius_pagenotfound_pagenotfound_new` | Updates handle `experius_pagenotfound_page_not_found_edit` (as declared in XML) |

### Storefront presentation (410 only)

| Item | Value |
|------|--------|
| **Layout handle** | `experius_pagenotfound_response_gone` |
| **Layout** | `1column` |
| **Block** | `Experius\PageNotFound\Block\Response\Gone` (`response.gone`) |
| **Template** | `Experius_PageNotFound::response/gone.phtml` |
| **JavaScript** | None in this module (`view` contains no `*.js`) |

Customers without a matching redirect still see the theme’s normal CMS 404 page; this module does not replace the default 404 layout except for the 410 forward path.

### Import redirects

#### CLI (CSV)

1. CSV `pagenotfound.csv`: two columns, **no header** — from URL, to URL.
2. Full URLs with `https://` (or scheme as stored).
3. Delimiter: semicolon (`;`).
4. Default path: `var/import/pagenotfound.csv` (under `DirectoryList::VAR_DIR`).

```bash
bin/magento experius_pagenotfound:import
```

| Option | Short | Description |
|--------|-------|-------------|
| `--file` | `-f` | Path to CSV (default: `var/pagenotfound.csv`) |
| `--from_url_replace_with` | `-fr` | Replace domain on from URLs |
| `--to_url_replace_with` | `-to` | Replace domain on to URLs |
| `--dry_run` | `-d` | Dry run; prints up to 10 rows |

Store ID on import: matched by from URL against store base URLs; otherwise default store view.

#### Magento Import (admin)

**System → Data Transfer → Import** — entity label **PageNotFound Redirect Import**, code `pagenotfound`, model `Experius\PageNotFound\Model\Import\Redirects`, behavior `Magento\ImportExport\Model\Source\Import\Behavior\Basic`.

Columns: `page_not_found_id`, `from_url`, `to_url`. Behaviors: append, replace, delete (per `Import/Redirects`).

## Technical reference

### CLI commands

| Command | Class | Description |
|---------|-------|-------------|
| `experius_pagenotfound:import` | `Experius\PageNotFound\Console\Command\Import` | CSV import (see above). |
| `experius_pagenotfound:clean` | `Experius\PageNotFound\Console\Command\Clean` | Deletes rows with `last_visited` older than configured or `--days` days. If **delete not empty redirect** is No, adds `AND to_url IS NULL`. |

### Cron jobs

| Job name | Group | Schedule | Instance | Method | Notes |
|----------|-------|----------|----------|--------|-------|
| `experius_pagenotfound_clean` | `default` | `0 3 * * *` | `Experius\PageNotFound\Cron\Clean` | `execute` | No-op (log only) when `is_cron_enabled` is false. |

Cleanup logic: `Experius\PageNotFound\Helper\UrlCleanUp`.

### Events and observers

| Area | Event name | Observer |
|------|------------|----------|
| `frontend` | `controller_action_predispatch_cms_noroute_index` | `Experius\PageNotFound\Observer\Controller\ActionPredispatch` |
| `frontend` | `controller_action_predispatch_experius_contentpage_noroute_index` | Same observer class |

No `etc/events.xml` (global/admin events) in this module.

### Plugins

None in `etc/di.xml`, `etc/adminhtml/di.xml`, or other `etc/**/*.xml` files.

### Preferences and DI

**Global `etc/di.xml`:**

| Preference / configuration | Target |
|--------------------------|--------|
| `PageNotFoundRepositoryInterface` | `Model\PageNotFoundRepository` |
| `PageNotFoundInterface` | `Model\PageNotFound` |
| `PageNotFoundSearchResultsInterface` | `Magento\Framework\Api\SearchResults` |
| Virtual type grid collection | `experius_page_not_found` + `ResourceModel\PageNotFound\Collection` |
| `CollectionFactory` key | `experius_page_not_found_grid_data_source` |
| `CommandList` | Registers Import and Clean commands |

**Adminhtml `etc/adminhtml/di.xml`:**

- Extends `ConfigurableObject` argument interpreter `classWhitelist` for UI component data providers (Magento 2.3.3+ admin grid compatibility per CHANGELOG).

### Service contracts (PHP API, not Web API)

`Experius\PageNotFound\Api\PageNotFoundRepositoryInterface`:

- `save`, `getById`, `getByFromUrl`, `getList`, `delete`, `deleteById`
- Implementation also provides `bulkDelete($ids)` for mass delete (not on interface).

`Experius\PageNotFound\Api\Data\PageNotFoundInterface` fields: `page_not_found_id`, `from_url`, `to_url`, `count`, `count_redirect`, `last_visited`, `store_id`.

### Web API endpoints

**None.** No `etc/webapi.xml` or GraphQL `schema.graphqls` in this repository.

### Database

**Table:** `experius_page_not_found` (resource: `default`, engine: InnoDB)

| Column | Type | Notes |
|--------|------|-------|
| `page_not_found_id` | int unsigned, identity | Primary key |
| `from_url` | varchar(520), nullable | Index `EXPERIUS_PAGE_NOT_FOUND_FROM_URL` |
| `to_url` | text, nullable | Redirect target or `410` |
| `count` | int, nullable | 404 hits |
| `count_redirect` | int, nullable | Redirect hits |
| `last_visited` | date, nullable | |
| `store_id` | smallint unsigned | Required |

Whitelist: `etc/db_schema_whitelist.json`.

### ACL resources (`etc/acl.xml`)

Under **System → Tools**:

| Resource ID | Title |
|-------------|-------|
| `Experius_PageNotFound::page_not_found` | 404 reports (parent) |
| `Experius_PageNotFound::page_not_found_save` | Save 404 reports |
| `Experius_PageNotFound::page_not_found_delete` | Delete 404 reports |
| `Experius_PageNotFound::page_not_found_update` | Update 404 reports |
| `Experius_PageNotFound::page_not_found_view` | View 404 reports |

Menu item uses `page_not_found_view`. Grid abstract controller uses `page_not_found_view` only.

### Translations / i18n

- No `i18n/*.csv` files ship with this module.
- User-visible strings use Magento `__()` in PHP and `translate="true"` on UI component / `system.xml` labels (translatable via theme/language packs).
- **[MANUAL.md](MANUAL.md)** includes Dutch documentation and embedded screenshot images.

### Frontend routes (`etc/frontend/routes.xml`)

| Front name | Route ID | Module |
|------------|----------|--------|
| `experius_pagenotfound` | `experius_pagenotfound` | `Experius_PageNotFound` |

Used for `response/gone` (410 page). Admin area uses separate `etc/adminhtml/routes.xml` with the same front name.

### Helpers

| Class | Role |
|-------|------|
| `Experius\PageNotFound\Helper\Settings` | Config paths and typed getters |
| `Experius\PageNotFound\Helper\UrlCleanUp` | SQL delete for cron/CLI cleanup |

## Uninstall

```bash
bin/magento module:disable Experius_PageNotFound
composer remove experius/module-pagenotfound
bin/magento setup:upgrade
bin/magento cache:flush
```

No automated removal of `experius_page_not_found` data.

## Changelog

Release history: **[CHANGELOG.md](CHANGELOG.md)**.