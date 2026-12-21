---
status: active
slug: merit-distribution-monthly-rate
owner_repo: rovas
created: 2026-12-21
updated: 2026-12-21
---

# Merit distribution: monthly rate (ME/month) metric

**Implement note (2026-12-21):** Rovas code ready. After deploy to rovdev:
`drush74 updb -y` (runs `rovas_merit_distribution_update_7001` cache bust) then
smoke curls below.

**Product:** Civic Home and Community profile show one Merit histogram with a
**Total | Monthly** switch (Monthly default). Monthly is a fairer comparison
that accounts for Rovas membership length: lifetime average
`total_me / months_active`, not calendar-month ledger earnings.

**Owner:** `rovas` (binning + lookup field). Civic already wires
`GET /rank/distribution?metric=` and bucket labels (`ME/month` /
`ME/mesiac`).

### Contract

#### 1. `GET /rovas/merit_distribution`

Unchanged path / auth (public; optional Bearer adds `user_*`).

**New query:** `metric=total|monthly_rate` (default `total` for backward
compatibility).

| `metric` | Value binned per user |
|----------|------------------------|
| `total` | `total_me` (unchanged) |
| `monthly_rate` | `total_me / months_active` |

**`months_active`:**

```
months_active = max(1, (now − {users}.created) / 30.437 days)
```

Use Drupal `{users}.created` (same clock as `member_since_year`). Clamp to at
least 1 so brand-new accounts are not inflated.

**Binning:** same decade-edge algorithm as today
([merit-distribution-decade-bins](../done/merit-distribution-decade-bins.md))
— linear edges `0, 1, 10, 100, …`, `bin_edges_log10` sentinel `≤ -20` then
integers. Exclude users with `total_me ≤ 0` (and thus rate ≤ 0) from bins, as
today.

**Response shape:** unchanged keys (`buckets`, `bin_edges_log10`,
`total_users`, optional `user_bucket_index`, `user_merits`, `username`).
When Bearer is present, `user_merits` must be in the **same units** as the
buckets (ME or ME/month).

**Cache:** separate cache key (or key segment) for `monthly_rate` vs `total`
so switching does not serve stale bins. Bust merits cache after deploy.

**Errors:** unknown `metric` → 400; otherwise unchanged.

#### 2. `GET /rovas/users_lookup`

Add **`merits_per_month`** (number): same formula as above; `0` when
`total_me ≤ 0`. Required so Civic can place a *viewed* public profile on the
monthly histogram (Bearer is the viewer, not the subject).

### Checklist

1. [x] Accept `metric` on `merit_distribution`; default `total`
2. [x] Compute monthly_rate values; reuse decade binning for those values
3. [x] Bearer `user_merits` / `user_bucket_index` match the requested metric
4. [x] Separate cache key for monthly vs total; clear merits cache on deploy
5. [x] Add `merits_per_month` on `users_lookup`
6. [ ] Deploy rovdev + smoke (human unless asked)

### Smoke test

```bash
# Total (unchanged behaviour)
curl -sS "https://dev.rovas.app/rovas/merit_distribution?metric=total" \
  -H "Accept: application/json" \
  | jq '{n: (.buckets|length), edges: .bin_edges_log10, counts: [.buckets[].count]}'

# Monthly rate
curl -sS "https://dev.rovas.app/rovas/merit_distribution?metric=monthly_rate" \
  -H "Accept: application/json" \
  | jq '{n: (.buckets|length), edges: .bin_edges_log10, counts: [.buckets[].count]}'

# Expect: HTTP 200; same shape as total; edges still decade-style; counts may
# differ from total; population (sum of counts) matches positive-ME users.

# users_lookup includes merits_per_month
curl -sS "https://dev.rovas.app/rovas/users_lookup?username=SOME_USER" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  | jq '{total_me, merits_per_month, member_since_year}'
```

### Civic will consume

- `GET /rank/distribution?metric=monthly_rate|total` (Civic default
  `monthly_rate`) → Home / Community `RankPanel` Total|Monthly switch.
- `users_lookup.merits_per_month` → `userMe` when the histogram is in monthly
  mode on a public profile.
- Bucket labels via `@civic/shared` `spelledBucketLabel(..., "monthly")` →
  `ME/month` / `ME/mesiac`.
