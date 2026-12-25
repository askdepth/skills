# Verification Checklist (`askdepth_lakehouse.sdk_events`)

## 1. Browser DevTools (Network tab, filter: `_ad`)

- `GET /_ad/v1/config` → **`200 OK`** (returns `mode`, `kill_switch`, `sampling_rate`, `tenant_id`).
- `POST /_ad/v1/collect` → **`202 Accepted`** (sent on navigation, dwell >= 1000 ms, block click, or `addToCart`).

## 2. User Smoke Actions

1. Open `/` and wait **>= 1.5 seconds** on each visible section (triggers `block_viewed` with `dwell_ms >= 1000`).
2. Click a product card or link inside a `<BlockSlot>` (triggers `block_clicked` or `pointer_clicked`).
3. Click **Add to Cart** (triggers `add_to_cart`, `action = 6`).

## 3. BigQuery Check

```sql
SELECT
  event_id,
  event_kind,
  action,
  block_id,
  block_type_id,
  dwell_ms,
  pointer_id,
  tenant_id,
  event_ts
FROM `askdepth_lakehouse.sdk_events`
ORDER BY event_ts DESC
LIMIT 20;
```

Expected `action` values (Contract B):
- `0` — `page_rendered` / `rum`
- `1` — `block_viewed` (`dwell_ms >= 1000`)
- `2` — `block_clicked`
- `3` — `pointer_clicked`
- `4` — `conversion`
- `5` — `dismiss`
- `6` — `add_to_cart`

## 4. Dashboard Live-Ping

Open **`https://askdepth.com/app/workspace/<slug>/settings/integrations`** and click **`Refresh ping`**.
The badge should switch to green **`Live · <event_kind>`**.
