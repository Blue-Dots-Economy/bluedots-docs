---
title: Maps & Address Search
description: How to configure the map, address search and geocoding for a Blue Dots instance, set up and restrict Google Maps keys, cap usage, and tune the map for large numbers of listings.
---

This page is for the system integrator (SI) and DevOps. It lists the settings for the map, address search and geocoding, and how to apply the provider the programme chose. Choosing a provider, its cost and its terms are covered in [Maps and Location](/about/maps-and-location/).

## Setups

| Setup | `VITE_MAP_PROVIDER` | Address search and geocoding |
|---|---|---|
| Default (nothing set) | `leaflet` (OpenStreetMap tiles) | Photon (`photon.komoot.io`) |
| Google | `google-maps` | Google Places and Google Geocoding (keys set) |
| Self-hosted Photon | `leaflet` | Your Photon server (`PHOTON_URL`, `VITE_PHOTON_URL`) |
| Mapbox map | `mapbox` | Photon |

The Leaflet map loads tiles from the public OpenStreetMap tile server (`tile.openstreetmap.org`). The tile address is not configurable yet. The public tile server and public Photon are best-effort services that may throttle or block heavy use.

:::caution[Set the Google map and the Google key together]
A Google key on its own switches address search to Google but leaves the map on Leaflet, because `VITE_MAP_PROVIDER` defaults to `leaflet`. Google's terms do not allow Google address data on a non-Google map. Whenever you set a Google browser key, also set `VITE_MAP_PROVIDER=google-maps`.
:::

## Signals UI settings

Runtime settings (`ui.runtimeConfig` in the Helm chart). A change needs a restart, not a rebuild.

| Setting | Default | What it does |
|---|---|---|
| `VITE_MAP_PROVIDER` | `leaflet` | `leaflet`, `google-maps` or `mapbox` |
| `VITE_GOOGLE_MAPS_API_KEY` | empty | Browser key for the Google map and Places autocomplete. Empty means Photon |
| `VITE_MAPBOX_ACCESS_TOKEN` | empty | Needed only with `mapbox` |
| `VITE_PHOTON_URL` | public Photon | Autocomplete server when there is no Google key |
| `VITE_GEO_COUNTRY` | empty | ISO 3166-1 alpha-2 code, for example `IN`, to restrict autocomplete to one country |
| `VITE_MAP_DEFAULT_CENTER` | empty (all of India) | Where the map opens, as `latitude,longitude` |
| `VITE_MAP_DEFAULT_ZOOM` | `12` | Opening zoom level |
| `VITE_MAP_MARKER_CAP` | `10000` | Most listings fetched per participant type for one map view, at every zoom |
| `VITE_MAP_CLUSTER_RADIUS_PX` | `80` | Screen distance in pixels within which listings merge into one bubble (20 to 300) |
| `VITE_MAP_CLUSTER_ZOOM_ANIM_MS` | `2000` | Zoom animation length when a Google-map bubble is clicked; `0` is instant |

## Signals API settings

| Setting | Default | What it does |
|---|---|---|
| `GOOGLE_GEOCODING_API_KEY` | empty | Server key for Google Geocoding when a listing is saved. Empty means Photon |
| `PHOTON_URL` | public Photon | Geocoding server when there is no Google key |
| `GEOCODING_COUNTRY` | empty | ISO alpha-2 code. Results outside the country, or that resolve only to a whole state or country, count as not found, so no vague pin is stored |
| `GEOCODING_BOUNDARY_PATH` | empty | GeoJSON country boundary. Caller-supplied points outside it fail with `400 LOCATION_OUTSIDE_COUNTRY`. Missing or unreadable disables the check with a warning at boot |
| `GEO_CACHE_TTL_SECONDS` | `2592000` (30 days) | How long a geocoding result is reused |
| `GEO_CACHE_NEGATIVE_TTL_SECONDS` | `3600` | How long a "not found" result is reused |
| `GEO_RETRY_ATTEMPTS`, `GEO_RETRY_BACKOFF_MS` | `2`, `300` | Retries on transient provider errors |
| `GEO_RESOLVE_DAILY_CAP` | `5000` | Daily cap on live provider calls for typed places in [search requests](/api/search-requests/) |
| `MARKERS_MAX_LIMIT` | `25000` (max 100,000) | Most listings one map request returns. Larger requests are capped. Keep it above `VITE_MAP_MARKER_CAP` |

Private addresses are offset by 100–250 m before storage, keyed so the same address always lands on the same point.

## Aggregator settings

The aggregator registration forms have their own address autocomplete.

| Setting | Default | What it does |
|---|---|---|
| `GOOGLE_MAPS_API_KEY` | empty | Browser key for Places autocomplete. Empty means Photon |
| `PHOTON_URL` | public Photon | Autocomplete server when there is no Google key |
| `geoCountry` (Helm value) | empty | ISO alpha-2 code to restrict autocomplete |

## Where the values go on a cloud deployment

With the [automation repository](https://github.com/Blue-Dots-Economy/bluedots-automation), the three Google keys go in the environment's `secrets.yaml`:

| Key in `secrets.yaml` | Becomes | Kind |
|---|---|---|
| `google_maps_api_key` | Signals `ui.runtimeConfig.VITE_GOOGLE_MAPS_API_KEY` | Browser |
| `aggregator_google_maps_api_key` | Aggregator `web.googleMapsApiKey` (the web pod's `GOOGLE_MAPS_API_KEY`) | Browser |
| `google_geocoding_api_key` | Signals `api.secrets.data.GOOGLE_GEOCODING_API_KEY` | Server |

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

4. Set the keys and `VITE_MAP_PROVIDER=google-maps`, then restart Signals UI, Signals API and the aggregator web app.

Clusters whose nodes run in public subnets have no NAT gateway, so egress uses each node's public IP, which changes when a node is replaced. Give them a fixed egress before restricting the server key by IP. Use separate keys and projects per environment so quotas and costs stay apart.

### Cap usage

- **Quotas** (APIs & Services → the API → Quotas): set a daily request quota on each API. This is the only hard stop; past it the API returns errors until the quota resets. A monthly free allowance of 70,000 is about 2,300 calls a day. Agree the value with the programme.
- **Budget alert** (Billing → Budgets & alerts): notification only; it does not stop usage.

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
| Listings saved without a map point | Server key rejected (wrong egress IP), or the address resolved only to a state | Check the egress IPs on the server key; check `GEOCODING_COUNTRY` results |
| Address suggestions from other countries | No country set | Set `VITE_GEO_COUNTRY`, `GEOCODING_COUNTRY` and the aggregator `geoCountry` |
| Suggestions slow or missing on the default setup | Public Photon throttling | Use Google or a self-hosted Photon |
| Google suggestions but a Leaflet map | Key set without `VITE_MAP_PROVIDER=google-maps` | Set the provider; this combination breaks Google's terms |
