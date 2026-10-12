# Schematy przepływów procesów (Process flows)

> Wygenerowane zgodnie z kodem na `develop` w commicie [`93e5b3c`](https://github.com/kkarpieszuk/wc-price-history/commit/93e5b3cc070e34cc8f9a15db92b2cc952f0d7118), 12.10.2026.

Dokumentacja **wszystkich głównych przepływów procesów** w darmowej wtyczce [WC Price History](https://github.com/kkarpieszuk/wc-price-history).

Źródło: kod w `app/PriorPrice/` (stan na gałąź `develop`). Diagramy w Mermaid. Terminy techniczne (Omnibus, hooks, REST) pozostawione po angielsku.

> **Pro (płatny addon):** w darmowej wtyczce widać tylko punkty rozszerzeń (`Helpers\Pro::is_pro()`, filtry/akcje). Pełne edytory historii i override cen to Pro — opisane skrótowo na końcu.

---

## Spis przepływów

1. [Bootstrap i rejestracja hooków](#1-bootstrap-i-rejestracja-hooków)
2. [Ustawienia admina](#2-ustawienia-admina)
3. [Automatyczne wyświetlanie na froncie](#3-automatyczne-wyświetlanie-na-froncie)
4. [Zapis historii przy tworzeniu / aktualizacji produktu](#4-zapis-historii-przy-tworzeniu--aktualizacji-produktu)
5. [Storage: post_meta vs tabele](#5-storage-post_meta-vs-tabele)
6. [Obliczanie najniższej ceny (Omnibus)](#6-obliczanie-najniższej-ceny-omnibus)
7. [Shortcode `[wc_price_history]`](#7-shortcode-wc_price_history)
8. [First scan (pierwszy skan katalogu)](#8-first-scan-pierwszy-skan-katalogu)
9. [Migracja legacy 1.1 (revisions → historia)](#9-migracja-legacy-11-revisions--historia)
10. [Migracja DB 3.0 (post_meta → tabele)](#10-migracja-db-30-post_meta--tabele)
11. [AJAX (admin)](#11-ajax-admin)
12. [Warianty (JSON + frontend.js)](#12-warianty-json--frontendjs)
13. [Podatki (Taxes)](#13-podatki-taxes)
14. [WooCommerce REST API](#14-woocommerce-rest-api)
15. [Duplikacja produktu](#15-duplikacja-produktu)
16. [Export debug](#16-export-debug)
17. [Educational tab / Marketing / Install](#17-educational-tab--marketing--install)
18. [Punkty styku z Pro](#18-punkty-styku-z-pro)
19. [Publiczne filtry i akcje](#19-publiczne-filtry-i-akcje)

---

## Diagram systemowy

```mermaid
flowchart LR
  subgraph Capture
    PU[ProductUpdates] --> HS[HistoryStorage]
    FS[FirstScan] --> HS
    M11[Migrations 1.1] --> HS
    DBM[DbMigration] --> TBL[(wc_price_history)]
    HS --> PM[(_wc_price_history meta)]
    HS --> TBL
  end
  subgraph Display
    PR[Prices / price_html] --> HS
    SC[Shortcode] --> PR
    VAR[Variations JSON] --> PR
    REST[ProductRestApi] --> PR
    FE[frontend.js] --> VAR
  end
  subgraph Admin
    SP[SettingsPage] --> OPT[(settings option)]
    AJ[Ajax] --> HS
    AJ --> DBM
    EX[Export] --> HS
  end
```

---

## 1. Bootstrap i rejestracja hooków

**Trigger:** załadowanie `plugin.php` → `plugins_loaded`.

**Klasy:** `plugin.php`, `Database\Install`, `Hooks`.

### Kroki

1. `register_activation_hook` → `Install::install` (tabele + `wc_price_history_db_version`).
2. Na `plugins_loaded`: brak WooCommerce → notice i **return** (bez dalszej logiki WC).
3. Safety: brak tabel lub inna wersja DB → `Install::install` (FTP update bez reactivate).
4. `new Hooks()` → `register_hooks()` → na `plugins_loaded` tworzy zależności i woła `register_hooks()` każdej klasy.

```mermaid
flowchart TD
  A[plugin.php] --> B[activation → Install::install]
  A --> C{plugins_loaded: WC aktywne?}
  C -->|nie| N[admin notice + stop]
  C -->|tak| D{tabele OK?}
  D -->|nie| I[Install::install]
  D -->|tak| E[Hooks::plugins_loaded]
  I --> E
  E --> F[Settings / Prices / Updates / FirstScan / Ajax / …]
```

**Efekty:** wszystkie hooki WP/WC wtyczki aktywne; tabele `{prefix}wc_price_history` i `{prefix}wc_price_history_meta`.

---

## 2. Ustawienia admina

**Trigger:** `admin_menu`, `admin_init`; zapis przez `options.php`.

**Klasy:** `SettingsPage`, `SettingsData`.

### Kroki

1. Submenu WooCommerce → **Price History** (`manage_woocommerce`).
2. `register_setting('wc_price_history_settings')`.
3. `SettingsData::set_defaults` uzupełnia brakujące klucze.
4. POST → update option; cache flag REST jest czyszczony.

### Kluczowe ustawienia

| Klucz | Znaczenie | Domyślnie |
|-------|-----------|-----------|
| `display_on` | product / shop / category / tag / related | product + shop |
| `display_when` | `always` \| `on_sale` | `on_sale` |
| `count_from` | `current_day` \| `sale_start` \| `sale_start_inclusive` | `sale_start` |
| `days_number` | okno Omnibus (dni) | `30` |
| `display_text` | szablon z `{price}`, `{days}` | „30-day low: {price}” |
| `old_history` | `hide` \| `current_price` \| `custom_text` | `custom_text` |
| `variable_product_defer_lowest_price` | placeholder do wyboru wariantu | off |
| `rest_api_show_lowest_price` / `rest_api_show_full_history` | pola w REST | off |
| `first_history_scan` | status FirstScan | `0` |

**Gałęzie UI:** Danger zone (clean / fix / first-scan AJAX), status storage (tables vs meta), box Pro gdy `!Pro::is_pro()`, akcje `wc_price_history_settings_page_*`.

**Efekty:** option `wc_price_history_settings`; link Settings na liście pluginów.

---

## 3. Automatyczne wyświetlanie na froncie

**Trigger:** filter `woocommerce_get_price_html`.

**Klasy:** `Prices`, `Taxes`, `FrontEndAssets` (`frontend.js` tylko na `is_product()`).

### Kroki (happy path)

1. `is_correct_place` — shop / product / related / category / tag (+ filter).
2. `is_not_correct_when` — przy `on_sale` i produkcie nie w promocji → skip.
3. Append `lowest_price_html`.
4. Filter `wc_price_history_lowest_price_html_pre` — jeśli numeric → od razu template (**typowy hook Pro**).
5. Variable + defer → placeholder HTML (bez obliczeń).
6. Inaczej: raw non-taxed → tax → filter taxed → template; przy `lowest ≤ 0` → `old_history`.

```mermaid
flowchart TD
  H[woocommerce_get_price_html] --> P{correct place?}
  P -->|nie| R[return html]
  P -->|tak| W{display when OK?}
  W -->|nie| R
  W -->|tak| Pre{pre filter numeric?}
  Pre -->|tak| T[display_from_template]
  Pre -->|nie| Def{variable + defer?}
  Def -->|tak| Ph[placeholder]
  Def -->|nie| Calc[raw → tax → filter]
  Calc --> Z{lowest > 0?}
  Z -->|nie| Old[handle_old_history]
  Z -->|tak| T
```

### Ważne gałęzie

- **Related:** wymaga checkbox `related_products` **lub** główny produkt / wariant rodzica.
- **Defer variable:** placeholder; realna wartość z `woocommerce_available_variation` + JS.
- **old_history:** hide / current_price / custom_text z `{price}`, `{days}`.
- **Tax:** zgodnie z `woocommerce_tax_display_shop`.

**Efekty:** HTML `<div class="wc-price-history prior-price lowest" data-product-id … data-original-price>`.

---

## 4. Zapis historii przy tworzeniu / aktualizacji produktu

**Trigger:**

- `woocommerce_new_product` / `woocommerce_new_product_variation`
- `woocommerce_update_product` / `woocommerce_save_product_variation`

**Klasa:** `ProductUpdates` → `HistoryStorage`.

### Nowy produkt

1. Skip gdy `ProductDuplicate::$is_during_duplication` lub `draft`.
2. Filter `wc_price_history_price_raw_non_taxed` na `get_price()`.
3. `add_first_price` (tables: now + −24h + −48h; meta: jeden timestamp).

### Aktualizacja

1. `remove_action` self na `woocommerce_update_product` (anti-recursion).
2. Skip draft; filtr raw price.
3. `add_price(..., on_change_only=false)` — **zawsze próbuje zapisać**.
4. Jeśli variable: dla każdej available variation `add_price` (bez filtra raw na wariancie).

```mermaid
flowchart TD
  U[new / update product hooks] --> D{draft?}
  D -->|tak| X[stop]
  D -->|nie| Dup{duplication flag?}
  Dup -->|tak new| X
  Dup -->|nie| P[raw price via filter]
  P --> N{new?}
  N -->|tak| F[add_first_price]
  N -->|nie| A[add_price]
  A --> V{variable?}
  V -->|tak| VV[add_price per variation]
```

**Efekty:** wiersze tabeli lub `_wc_price_history` post_meta.

---

## 5. Storage: post_meta vs tabele

**Trigger:** każde wywołanie metod `HistoryStorage`.

**Klasy:** `HistoryStorage` (adapter), `HistoryStorageTable`, `Database\DbMigration`, `Database\Install`.

### Decyzja `should_use_tables()`

1. Stała `WC_PRICE_HISTORY_USE_POST_META` → zawsze post_meta (troubleshooting / rollback).
2. Tabele istnieją **i** status migracji ∈ {`completed`, `not_needed`} → tabele.
3. Inaczej → post_meta (np. migracja pending / in_progress).

| Aspekt | post_meta | tabele |
|--------|-----------|--------|
| Klucz / tabela | `_wc_price_history` | `{prefix}wc_price_history` (+ meta) |
| Czas | Unix z offsetem WP | `date_gmt` UTC (+ konwersje) |
| First price | teraz | teraz + 24h + 48h wstecz |
| `fix_history` | prepend day | no-op |
| Meta wiersza | — | np. `was_on_sale` |

**Efekty:** jednolite API `get_minimal` / `get_minimal_from_sale_start` / `get_history` / `add_*` / `clean` / `delete`.

---

## 6. Obliczanie najniższej ceny (Omnibus)

**Trigger:** pośrednio z Prices / Shortcode / Variations / REST.

**Klasy:** `Prices`, `HistoryStorage` / `HistoryStorageTable`, `SaleStartDate`.

### `count_from`

| Wartość | Gdy produkt on sale |
|---------|---------------------|
| `current_day` | MIN w ostatnich N dniach od teraz — **może zawierać cenę promo** |
| `sale_start` | Okno `[sale_start − N days, sale_start)` — **wyklucza** moment startu (`<`) |
| `sale_start_inclusive` | Koniec = sale_start + 1 day; porównanie `<=` — **włącza** cenę promo |

Gdy nie on sale (lub `current_day`): zawsze `get_minimal(id, days)`.

### `SaleStartDate::resolve` (od 3.2.7)

1. `product->get_date_on_sale_from()`.
2. Jeśli null i Variable: najwcześniejsza data wśród **on-sale** variations.
3. Null → log WooCommerce (`source: wc-price-history`) + fallback `get_minimal`.

### Okno sale-start

- Ceny w oknie + **carry-forward** ostatniej ceny sprzed cutoff.
- Filter `wc_price_history_sale_start_window_candidates`.
- MIN spośród wartości `> 0`.

### Variable parent (defer OFF, od 3.2.7)

- `count_from` sale-based → min lowest wśród **on-sale** available variations.
- Inaczej → min wśród wszystkich available variations.
- Brak kandydatów → ścieżka parent product.

```mermaid
flowchart TD
  Prod[WC_Product] --> V{Variable?}
  V -->|tak| Agg[aggregate Omnibus z wariantów]
  V -->|nie| S{count_from sale_* AND on_sale?}
  Agg --> S2[per variation get_lowest]
  S -->|nie| M[get_minimal last N days]
  S -->|tak| R[SaleStartDate.resolve]
  R -->|null| Log[logger + get_minimal]
  R -->|date| W[window + carry-forward]
  W --> Min[min > 0]
```

---

## 7. Shortcode `[wc_price_history]`

**Trigger:** `init` → `add_shortcode`.

**Klasa:** `Shortcode` (liczy przez `Prices` od 3.2.7).

### Atrybuty

- `id` — domyślnie bieżący produkt
- `show_currency` — domyślnie `1`

### Kroki

1. Brak / nieprawidłowy produkt → `''`.
2. Variable + defer → placeholder + ukryty span ceny (JS pokaże przy `found_variation`).
3. Else: raw → tax → filter → `wc_price` → wrapper `.wc-price-history-shortcode`.

### Różnice vs auto display

| | Auto (`price_html`) | Shortcode |
|--|---------------------|-----------|
| Place / when | tak | **nie** |
| Szablon `{price}` | tak | tylko cena |
| old_history | tak | puste gdy lowest falsy |
| Defer variable | placeholder w `.prior-price` | `.wc-price-history-shortcode--defer` |

---

## 8. First scan (pierwszy skan katalogu)

**Trigger:** `admin_init` (batche), `admin_notices`.

**Klasa:** `FirstScan`; status w settings `first_history_scan`: `0` / `1` / `2`.

### Kroki

1. Jeśli finished → success notice (dismiss przez user meta / AJAX).
2. Else → notice „scanning…”.
3. Query: publish products z `_price > 0` **bez** post_meta `_wc_price_history`.
4. Pusta kolejka → FINISHED + `DbMigration::mark_completed_for_fresh_install`.
5. Else IN_PROGRESS + `fill_empty_history` max **50** produktów / request admin.

> Query nadal opiera się o **brak post_meta**, nawet gdy aktywne są tabele.

**Efekty:** początkowa historia; status skanu; flaga fresh install migracji.

---

## 9. Migracja legacy 1.1 (revisions → historia)

**Trigger:** `plugins_loaded`.

**Klasa:** `Migrations`; option `wc_price_history_migration_1_1_products_to_migrate`.

### Kroki

1. `never_started` → zbierz product IDs do option.
2. Batch 50: włącz support revisions; z każdej revision `_price` → `add_historical_price`.
3. Update queue / finished.

**Efekty:** wpisy historii z dawnych revisionów WooCommerce.

---

## 10. Migracja DB 3.0 (post_meta → tabele)

**Trigger:** admin notice / przycisk → AJAX `wc_price_history_migrate_batch` (`migration.js`).

**Klasy:** `Database\DbMigration`, `Database\AdminNotice`, `Ajax`.

### Statusy

`not_needed` → `pending` → `in_progress` → `completed`

### `needs_migration`

- fresh_done → `not_needed`
- completed / in_progress → false
- istnieje `_wc_price_history` meta → true
- else → `not_needed`

### Batch (`migrate_batch`)

1. Lock 60s; pending → init totals.
2. Batch **20** produktów (bez wierszy w tabeli, nie na liście migrated).
3. Meta history → INSERT IGNORE (UTC); pusta meta → wiersz z bieżącą ceną.
4. Failures też oznaczane jako migrated (bez nieskończonego retry).
5. Done → `completed` + update DB version.

```mermaid
stateDiagram-v2
  [*] --> Check
  Check --> not_needed: brak meta / fresh
  Check --> pending: jest _wc_price_history
  pending --> in_progress: Update Database / first batch
  in_progress --> completed: brak remaining
  completed --> [*]
```

**Efekty:** wiersze tabel; progress options; logi `[wc pricehistory db migration]`.  
**Legacy meta nie jest kasowana** — rollback: `define('WC_PRICE_HISTORY_USE_POST_META', true);` w `wp-config.php`.

---

## 11. AJAX (admin)

| Action (`wp_ajax_*`) | Efekt |
|----------------------|--------|
| `wc_price_history_first_scan_finished_notice_dismissed` | dismiss notice (user meta) |
| `wc_price_history_clean_history` | truncate tables / delete all meta |
| `wc_price_history_fix_history` | tylko post_meta: prepend dzień przed earliest; **no-op na tables** |
| `wc_price_history_force_first_scan_end` | FirstScan → FINISHED |
| `wc_price_history_restart_first_scan` | FirstScan → NOT_STARTED |
| `wc_price_history_migrate_batch` | `DbMigration::migrate_batch` |
| `wc_price_history_migration_notice_dismissed` | dismiss completed notice |
| `wc_price_history_export_product_with_price_history` | dump debug produktu |

Capability: zwykle `manage_woocommerce` + nonce `wc_price_history`.  
JS: `admin.js`, `migration.js`, `export.js`.

---

## 12. Warianty (JSON + frontend.js)

**Trigger:** filter `woocommerce_available_variation`; FE `found_variation` / `reset_data`.

**Klasy:** `Variations`, `assets/js/frontend.js`.

### Kroki

1. `Prices::get_lowest_price_raw_taxed(variation)`.
2. Jeśli `≤ 0` → bieżąca cena wariantu (jeśli `> 0`).
3. Filter `wc_price_history_variations_add_history_lowest_price`.
4. Pole `_wc_price_history_lowest_price` w JSON.
5. JS aktualizuje `.wc-price-history-lowest-raw-value` / shortcode defer show/hide; `reset_data` przywraca `data-original-price`.

**Efekty:** payload wariantu + aktualizacja DOM na stronie produktu.

---

## 13. Podatki (Taxes)

**Trigger:** wywołania z Prices / Shortcode / Variations / REST.

**Klasa:** `Taxes::apply_taxes`.

- `woocommerce_tax_display_shop === 'incl'` → `wc_get_price_including_tax`
- inaczej → excluding

Zapis historii używa surowego `get_price()` przez filter `wc_price_history_price_raw_non_taxed` (można podmienić przed zapisem).

---

## 14. WooCommerce REST API

**Trigger:** `woocommerce_rest_prepare_product_object` / `_variation_object`.

**Klasa:** `ProductRestApi` + flagi w Settings.

1. Flagę wyłączone → bez zmian.
2. `wc_price_history.lowest` = taxed lowest.
3. `wc_price_history.history` = mapa timestamp → price (`fill_empty=false`).

**Uwagi:** nie dotyczy Store API (`wc/store`); dane widoczne dla każdego, kto czyta produkty przez REST, gdy włączone.

---

## 15. Duplikacja produktu

**Trigger:** `woocommerce_product_duplicate_before_save`, `woocommerce_product_duplicate`.

**Klasa:** `ProductDuplicate`.

1. Flaga `$is_during_duplication` → skip `start_price_history`.
2. Po duplikacie: `delete_post_meta(duplicate, '_wc_price_history')`.

> Czyści wyłącznie **post_meta**. Przy table storage nie ma tu osobnego kasowania wierszy tabeli.

---

## 16. Export debug

**Trigger:** metabox produktu → AJAX.

**Klasa:** `Export`.

Zbiera: settings, diagnostykę storage, ceny / sale_start / historię; dla variable — tablicę variations. Klient pobiera JSON (`export.js`).

To **debug free**, nie edytor Pro.

---

## 17. Educational tab / Marketing / Install

| Przepływ | Trigger | Efekt |
|----------|---------|--------|
| EducationalTab | product write panels | Teaser Pro (CTA); **nie rejestruje się** gdy `Pro::is_pro()` |
| Marketing | `plugin_row_meta`, settings rate-us | linki reviews / wcpricehistory.com |
| Install | activation + safety `plugins_loaded` | tabele + `wc_price_history_db_version` (`2.0.0`) |

---

## 18. Punkty styku z Pro

Wykrywanie: `PriorPrice\Helpers\Pro::is_pro()` → `defined('WC_PRICE_HISTORY_EDITOR_PLUGIN_URL')`.

| W free | Gdy Pro aktywne |
|--------|-----------------|
| Box upsell na Settings | ukryty |
| EducationalTab | nie rejestrowany (Pro ma własny editor) |
| `do_action('wc_price_history_settings_page_fields')` / `_danger_zone` | miejsca na pola Pro |
| Filter `wc_price_history_lowest_price_html_pre` | typowy override najniższej ceny |

Szczegóły edytora historii, ręcznego override i exportów Pro — w repozytorium / docs Pro; nie blokują działania free.

---

## 19. Publiczne filtry i akcje

### Filters

| Hook | Gdzie |
|------|--------|
| `wc_price_history_lowest_price_html_pre` | Prices — early override |
| `wc_price_history_lowest_price_html_raw_value_taxed` | Prices, Shortcode |
| `wc_price_history_is_correct_place` | Prices |
| `wc_price_history_is_not_correct_when` | Prices |
| `wc_price_history_display_from_template` | Prices |
| `wc_price_history_price_raw_non_taxed` | capture, fill, old_history, migration |
| `wc_price_history_sale_start_window_candidates` | HistoryStorage / Table |
| `wc_price_history_variations_add_history_lowest_price` | Variations |

### Actions

| Hook | Gdzie |
|------|--------|
| `wc_price_history_settings_page_fields` | Settings form |
| `wc_price_history_settings_page_danger_zone` | Danger zone |
| `wc_price_history_settings_page_rate_us_text` | Settings; Marketing |

### Opcje / meta / stałe

- Options: `wc_price_history_settings`, `wc_price_history_db_version`, `wc_price_history_migration_*`, `wc_price_history_migration_1_1_products_to_migrate`
- Post meta: `_wc_price_history`
- Force legacy: `WC_PRICE_HISTORY_USE_POST_META`
- Pro: `WC_PRICE_HISTORY_EDITOR_PLUGIN_URL`

---

## Szybkie przypomnienia

- Domyślna konfiguracja jest Omnibus-oriented: `on_sale` + `sale_start` + 30 dni.
- Historia jest per produkt / wariant; parent variable (defer off) od 3.2.7 agreguje Omnibus z wariantów.
- Brak sale start date → fallback do okna „ostatnie N dni” + log w WooCommerce → Status → Logs.
- Migracja 3.0 nie kasuje meta.
- `fix_history` działa tylko na legacy post_meta.
- Shortcode ≠ auto display (inne reguły widoczności).
