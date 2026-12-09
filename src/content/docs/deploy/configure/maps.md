---
title: Maps & Address Search
description: How to configure the map, address search and geocoding for a Blue Dots instance, set up and restrict Google Maps or Mappls keys, cap usage, and tune the map for large numbers of listings.
---

This page is for the system integrator (SI) and DevOps. It lists the settings for the map, address search and geocoding, and how to apply the provider the programme chose. Choosing a provider, its cost and its terms are covered in [Maps and Location](/about/maps-and-location/).

## Setups

| Setup | `VITE_MAP_PROVIDER` | Address search and geocoding |
|---|---|---|
| Default (nothing set) | `leaflet` (OpenStreetMap tiles) | Photon (`photon.komoot.io`) |
| Google | `google-maps` | Google Places and Google Geocoding (keys set) |
| Mappls (MapmyIndia, India only) | `mappls` | Mappls search plugin in the browser, Mappls Geocode on the server (keys set) |
| Self-hosted Photon | `leaflet` | Your Photon server (`MAP_GEOCODER_URL`, `VITE_MAP_SEARCH_URL`) |

The Leaflet map loads tiles from the public OpenStreetMap tile server (`tile.openstreetmap.org`) unless `VITE_MAP_TILES_URL` points at your own. The public tile server and public Photon are best-effort services that may throttle or block heavy use, and Blue Dots logs a warning at startup while it uses them.

Set the provider on both the Signals UI (`VITE_MAP_PROVIDER`) and the Signals API (`MAP_PROVIDER`), and on the aggregator (`MAP_PROVIDER`), to the same value.

:::caution[Set the map and its key together]
A Google or Mappls key on its own does not switch the map. Google's and Mappls' terms do not allow their address data on another provider's map. Whenever you set a provider key, also set the provider to `google-maps` or `mappls`.
:::

## Signals UI settings

Runtime settings (`ui.runtimeConfig` in the Helm chart). A change needs a restart, not a rebuild.

| Setting | Default | What it does |
|---|---|---|
| `VITE_MAP_PROVIDER` | `leaflet` | `leaflet`, `google-maps` or `mappls`. Any other value turns the map and address search off |
| `VITE_MAP_PROVIDER_API_KEY` | empty | Browser key for the chosen provider: the Google browser key, or the Mappls Web Application key. Replaces `VITE_GOOGLE_MAPS_API_KEY`, which is still read for one release |
| `VITE_MAP_TILES_URL` | public OpenStreetMap | Tile address for the Leaflet map |
| `VITE_MAP_SEARCH_URL` | public Photon | Autocomplete server for the Leaflet map. Replaces `VITE_PHOTON_URL`, which is still read for one release |
| `VITE_GEO_COUNTRY` | empty | ISO 3166-1 alpha-2 code, for example `IN`, to restrict autocomplete to one country |
| `VITE_MAP_DEFAULT_CENTER` | empty (all of India) | Where the map opens, as `latitude,longitude` |
| `VITE_MAP_DEFAULT_ZOOM` | `5` | Opening zoom level |
| `VITE_MAP_MARKER_CAP` | `10000` | Most listings fetched per participant type for one map view, at every zoom |
| `VITE_MAP_CLUSTER_RADIUS_PX` | `80` | Screen distance in pixels within which listings merge into one bubble (20 to 300) |
| `VITE_MAP_CLUSTER_ZOOM_ANIM_MS` | `2000` | Zoom animation length when a Google-map bubble is clicked; `0` is instant |

## Signals API settings

| Setting | Default | What it does |
|---|---|---|
| `MAP_PROVIDER` | empty | `leaflet`, `google-maps` or `mappls`. Checked at startup: an unknown value, or `google-maps` / `mappls` without a key, stops the API from starting. Unset keeps the old rule (Google when `GOOGLE_GEOCODING_API_KEY` is set, else Photon) for one release |
| `MAP_PROVIDER_API_KEY` | empty | Server key for geocoding a listing when it is saved: the Google server key, or the Mappls Cloud Application key. Replaces `GOOGLE_GEOCODING_API_KEY`, which is still read for one release |
| `MAP_GEOCODER_URL` | public Photon | Geocoding server with `leaflet`. Replaces `PHOTON_URL`, which is still read for one release |
| `GEOCODING_COUNTRY` | empty | ISO alpha-2 code. Results outside the country, or that resolve only to a whole state or country, count as not found, so no vague pin is stored. With `mappls` it must be `IN` or empty |
| `GEOCODING_BOUNDARY_PATH` | empty | GeoJSON country boundary. Caller-supplied points outside it fail with `400 LOCATION_OUTSIDE_COUNTRY`. Missing or unreadable disables the check with a warning at boot |
| `GEO_CACHE_TTL_SECONDS` | `2592000` (30 days) | How long a geocoding result is reused. `0` turns this cache off |
| `GEO_CACHE_NEGATIVE_TTL_SECONDS` | `3600` | How long a "not found" result is reused. `0` turns this cache off |
| `GEO_RETRY_ATTEMPTS`, `GEO_RETRY_BACKOFF_MS` | `2`, `300` | Retries on transient provider errors |
| `GEO_RESOLVE_DAILY_CAP` | `5000` | Daily cap on live provider calls for typed places in [search requests](/api/search-requests/) |
| `GEO_CREATE_DAILY_CAP` | empty (no cap) | Daily cap (UTC) on live provider calls when listings are saved without a picked point. Past it, listings are saved without a map point until the next day |
| `MARKERS_MAX_LIMIT` | `25000` (max 100,000) | Most listings one map request returns. Larger requests are capped. Keep it above `VITE_MAP_MARKER_CAP` |

Private addresses are offset by 100–250 m before storage, keyed so the same address always lands on the same point.

When someone picks an address suggestion, the browser sends its point with the listing, and the server does not geocode it again. The server key is used only for addresses that arrive without a point: text typed without picking a suggestion, bulk uploads, and aggregator submissions where no suggestion was picked.

## Aggregator settings

The aggregator registration forms have their own address autocomplete.

| Setting | Default | What it does |
|---|---|---|
| `MAP_PROVIDER` | empty | `mappls` uses the Mappls search plugin; `leaflet` forces Photon; empty or `google-maps` uses Google when its key is set, else Photon |
| `GOOGLE_MAPS_API_KEY` | empty | Browser key for Places autocomplete. Empty means Photon |
| `MAPPLS_WEB_KEY` | empty | Mappls Web Application key, used with `mappls`. The aggregator needs no Mappls server key: Signals geocodes what arrives without a point |
| `MAPPLS_SEARCH_TIMEOUT_MS` | `8000` | How long a Mappls lookup may take before the pick is kept without a point |
| `PHOTON_URL` | public Photon | Autocomplete server when there is no Google key |
| `geoCountry` (Helm value) | empty | ISO alpha-2 code to restrict autocomplete |

## Where the values go on a cloud deployment

With the [automation repository](https://github.com/Blue-Dots-Economy/bluedots-automation), the provider is set once through the `_map_provider` anchor in `global-values.yaml` (`leaflet`, `google-maps` or `mappls`), which feeds Signals UI, Signals API and the aggregator. The keys go in the environment's `secrets.yaml`. For Google:

| Key in `secrets.yaml` | Becomes | Kind |
|---|---|---|
| `google_maps_api_key` | Signals `ui.runtimeConfig.VITE_GOOGLE_MAPS_API_KEY` | Browser |
| `aggregator_google_maps_api_key` | Aggregator `web.googleMapsApiKey` (the web pod's `GOOGLE_MAPS_API_KEY`) | Browser |
| `google_geocoding_api_key` | Signals `api.secrets.data.GOOGLE_GEOCODING_API_KEY` | Server |

The automation still renders the Google keys under their old names, which Signals reads for one release. Moving them to the new names is tracked in [bluedots-automation#365](https://github.com/Blue-Dots-Economy/bluedots-automation/issues/365).

For Mappls (rendered only when the provider is `mappls`, so a Google deployment is unaffected):

| Key in `secrets.yaml` | Becomes | Kind |
|---|---|---|
| `mappls_web_key` | Signals `ui.mapplsWebKey` (`VITE_MAP_PROVIDER_API_KEY`) and aggregator `web.mapplsWebKey` (`MAPPLS_WEB_KEY`) | Browser |
| `mappls_cloud_key` | Signals `api.mapplsCloudKey` (`MAP_PROVIDER_API_KEY`) | Server |

An existing `global-values.yaml` that predates the `_map_provider` anchor must add it and point `api.config.MAP_PROVIDER`, `ui.runtimeConfig.VITE_MAP_PROVIDER` and `web.mapProvider` at it.

`VITE_MAP_PROVIDER`, `VITE_MAP_MARKER_CAP`, `VITE_MAP_CLUSTER_RADIUS_PX` and the other UI values go in `global-values.yaml` under `ui.runtimeConfig`. The country is set once through the `_geo_country` anchor. See [Configuration](/deploy/configure/configuration/) for the other values.

## Set up Google Maps

1. Create a Google Cloud project and attach a billing account with a payment method. Google serves these APIs only with billing on, even inside the free allowance.
2. Enable **Maps JavaScript API**, **Places API (New)** and **Geocoding API**.
3. Create three keys, because a key accepts only one kind of application restriction:

| Key | API restriction | Application restriction |
|---|---|---|
| Signals browser key | Maps JavaScript API, Places API (New) | HTTP referrers: `https://<each Signals host>/*` |
| Aggregator browser key | Maps JavaScript API, Places API (New) | HTTP referrers: `https://<aggregator host>/*` |
| Signals server key | Geocoding API | IP addresses: the cluster's egress IPs. On AWS, every NAT gateway IP (one per availability zone): `cd network && terragrunt output nat_gateway_public_ips` |

4. Set the keys: the Signals browser key as `VITE_MAP_PROVIDER_API_KEY`, the Signals server key as `MAP_PROVIDER_API_KEY`, and the aggregator browser key as `GOOGLE_MAPS_API_KEY`. Set the provider to `google-maps` on Signals UI (`VITE_MAP_PROVIDER`), Signals API (`MAP_PROVIDER`) and the aggregator (`MAP_PROVIDER`), then restart all three.

Clusters whose nodes run in public subnets have no NAT gateway, so egress uses each node's public IP, which changes when a node is replaced. Give them a fixed egress before restricting the server key by IP. Use separate keys and projects per environment so quotas and costs stay apart.

### Cap usage

- **Quotas** (APIs & Services → the API → Quotas): set a daily request quota on each API. This is the only hard stop; past it the API returns errors until the quota resets. A monthly free allowance of 70,000 is about 2,300 calls a day. Agree the value with the programme.
- **Budget alert** (Billing → Budgets & alerts): notification only; it does not stop usage.
- **Blue Dots cap** (Google or Mappls): `GEO_CREATE_DAILY_CAP` limits the lookups made when listings are saved, and `GEO_RESOLVE_DAILY_CAP` the lookups from search requests.

### Provider speed

Measured on seven instances over the 30 days to 29 November 2026 (Google Maps Platform → Metrics):

| API | Median | 95th percentile |
|---|---|---|
| Places API (New) | 19 ms | 60 ms |
| Maps JavaScript API | 42 ms | 64 ms |
| Geocoding API | 104 ms | 240 ms |

Geocoding runs on the server when a listing is saved, so its time adds to the save request on a cache miss.

### Check it works

- Type part of an address into a location field. Suggestions should include small localities.
- The Google map shows a Map / Satellite switch and Google attribution.
- Google Maps Platform → Metrics shows calls per API within a few minutes. Billing reports count billable events by SKU, which can differ slightly from the request counts on the APIs dashboard.

## Set up Mappls

Mappls (MapmyIndia) covers India only.

1. Get two applications from Mappls:
   - a **Web Application** for the browser: the map, the search plugin, and the point of a picked suggestion;
   - a **Cloud Application** for the server: geocoding addresses that arrive without a point.
2. Ask Mappls to enable coordinates on both: Place Details on the Web Application and Geocode on the Cloud Application. They are not on by default. Without them a picked or typed address gets no point, and the API logs a `config_error`.
3. Restrict the Web Application key to each Signals and aggregator host (domain whitelisting in the Mappls console). Mappls can also whitelist a static IP.
4. For dark mode, ask Mappls to enable the `standard-night` style on the account. Without it the map stays on the day style in dark mode.
5. Set `mappls` as the provider and the two keys, set `GEOCODING_COUNTRY` to `IN` or leave it empty, then restart Signals UI, Signals API and the aggregator web app.

Mappls counts a transaction each time results are fetched, and counts the search and the point lookup separately. Agree the pricing and the terms on keeping map points with MapmyIndia before going live (see [Maps and Location](/about/maps-and-location/)).

### Check it works

- The map shows Mappls tiles and "Powered by Mappls".
- Type part of an address into a location field and pick a suggestion. After saving, the listing sits at the right place on the map.
- The Signals API log has no `config_error` from the geocoder.

## How far the map scales

The map requests listings for the visible area (a bounding box), separately for each participant type, up to `VITE_MAP_MARKER_CAP` per type. When an area holds more, it shows "N+ in this area" and asks the visitor to zoom in. Listings cluster at every zoom. A bubble whose listings share one point offers "View these N in the list".

Test results from signals-dpg#896, with 5,000 to 300,000 listings per participant type:

| Measure | Result |
|---|---|
| Pan and zoom | Smooth up to 2 lakh (200,000) listings per type |
| First draw on a low-end phone | 4.7 s at 50,000 listings; 8.8 s at 1 lakh |
| Memory, Leaflet against Google Maps | Leaflet used 15–30% less |

Tuning:

- Keep `VITE_MAP_MARKER_CAP` at or below 50,000 where many visitors use low-end phones. The automation template sets 24,999.
- If you raise `VITE_MAP_MARKER_CAP` to 25,000 or more, raise `MARKERS_MAX_LIMIT` above it. Otherwise the map renders nothing, because the UI asks for one more than the cap.
- Many listings resolve to the same locality centre. A larger `VITE_MAP_CLUSTER_RADIUS_PX` merges them into fewer bubbles; a smaller one shows more separate pins.

## Troubleshooting

| Symptom | Usual cause | Fix |
|---|---|---|
| Map is blank after raising the listing cap | `VITE_MAP_MARKER_CAP` at or above `MARKERS_MAX_LIMIT` | Raise `MARKERS_MAX_LIMIT` above the cap |
| Google map fails to load | Maps JavaScript API not enabled, or the page's host missing from the key's referrers | Enable the API; add `https://<host>/*` to the browser key |
| Listings saved without a map point | Server key rejected (wrong egress IP), the address resolved only to a state, `GEO_CREATE_DAILY_CAP` reached (logged as `spend_cap`), or the Mappls hourly/daily transaction limit reached (logged as `quota`) | Check the egress IPs on the server key; check `GEOCODING_COUNTRY` results; raise the cap or the Mappls limit |
| Address suggestions from other countries | No country set | Set `VITE_GEO_COUNTRY`, `GEOCODING_COUNTRY` and the aggregator `geoCountry` |
| Suggestions slow or missing on the default setup | Public Photon throttling | Use Google, Mappls or a self-hosted Photon |
| Listings geocoded by Google but shown on a Leaflet map | `MAP_PROVIDER` unset on the Signals API while the old `GOOGLE_GEOCODING_API_KEY` is set | Set `MAP_PROVIDER` (and `VITE_MAP_PROVIDER`) to `google-maps`; this combination breaks Google's terms |
| Signals API does not start: `MAP_PROVIDER=mappls requires MAP_PROVIDER_API_KEY.` | Mappls Cloud Application key missing | Set `mappls_cloud_key` (or `MAP_PROVIDER_API_KEY`) |
| Signals API does not start: `MAP_PROVIDER=mappls covers India only` | `GEOCODING_COUNTRY` set to another country | Set it to `IN` or leave it empty |
| Mappls map or suggestions fail to load | The page's host is not whitelisted on the Web Application key | Add the host in the Mappls console |
| Picked Mappls address saved without a map point; `config_error` in the logs | Coordinates not enabled on the Mappls applications | Ask Mappls to enable Place Details (web) and Geocode (cloud) coordinates |
| Mappls map stays light in dark mode | `standard-night` style not enabled on the account | Ask Mappls to enable it |
