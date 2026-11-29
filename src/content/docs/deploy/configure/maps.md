---
title: Maps & Address Search
description: How to choose and configure the map and address search for a Blue Dots instance, what it costs on Google Maps, how many listings the map handles, and the provider terms to check before going live.
---

Blue Dots uses location in three places. People see blue dots on a map. When someone types an address into a form, address search suggests places as they type. And when a listing is saved, Signals turns its address into a map point (geocoding). This page covers how to set up all three, what they cost, and how far the map scales.

## Choose a setup

The map, address search and geocoding each have their own setting. Pick one of these combinations.

| Setup | Map | Address search and geocoding | Cost | Use it for |
|---|---|---|---|---|
| **Default** (nothing set) | Leaflet with OpenStreetMap tiles | Photon (`photon.komoot.io`) | Free | Local development, demos and small trials |
| **Google** | Google Maps | Google Places and Google Geocoding | Free up to a monthly allowance, then per call | Production, where address quality matters |
| **Mapbox map** | Mapbox | Photon | Mapbox pricing | Only if you already have a Mapbox account |

The default setup needs no account, but it relies on two free community services. The public OpenStreetMap tile server and the public Photon server are meant for light use and can throttle or block heavy traffic without notice. Photon also misses many Indian localities and handles partial addresses poorly. For a public production instance, use Google, or host your own Photon server and set `PHOTON_URL` and `VITE_PHOTON_URL` to it.

:::caution[Set the Google map and the Google key together]
Setting a Google key on its own switches address search to Google but leaves the map on Leaflet, because `VITE_MAP_PROVIDER` defaults to `leaflet`. Google's terms do not allow Google address data on a non-Google map. If you use a Google key, also set `VITE_MAP_PROVIDER=google-maps`.
:::

## Settings

### Signals web app (map and address search)

These are runtime settings of the Signals UI (`ui.runtimeConfig` in the Helm chart), so a change needs a restart, not a rebuild.

| Setting | Default | What it does |
|---|---|---|
| `VITE_MAP_PROVIDER` | `leaflet` | `leaflet`, `google-maps` or `mapbox` |
| `VITE_GOOGLE_MAPS_API_KEY` | empty | Browser key for the Google map and Google address search. Empty means Photon |
| `VITE_MAPBOX_ACCESS_TOKEN` | empty | Needed only with `mapbox` |
| `VITE_PHOTON_URL` | public Photon | Address search server when there is no Google key |
| `VITE_GEO_COUNTRY` | empty | Two-letter country code, for example `IN`, to limit address suggestions to one country |
| `VITE_MAP_DEFAULT_CENTER` | empty (all of India) | Where the map opens, as `latitude,longitude`, for example `12.9716,77.5946` |
| `VITE_MAP_DEFAULT_ZOOM` | `12` | How far in the map opens |
| `VITE_MAP_MARKER_CAP` | `10000` | The most listings loaded per participant type for one map view. See [How far the map scales](#how-far-the-map-scales) |
| `VITE_MAP_CLUSTER_RADIUS_PX` | `80` | How close listings must be on screen, in pixels, to merge into one bubble (20 to 300) |

### Signals API (geocoding when a listing is saved)

| Setting | Default | What it does |
|---|---|---|
| `GOOGLE_GEOCODING_API_KEY` | empty | Server key for Google Geocoding. Empty means Photon |
| `PHOTON_URL` | public Photon | Geocoding server when there is no Google key |
| `GEOCODING_COUNTRY` | empty | Two-letter country code. Addresses outside the country, or that only match a whole state or country, are treated as not found, so no vague pin is stored |
| `GEOCODING_BOUNDARY_PATH` | empty | A country boundary file. Points sent by a partner system that fall outside it are rejected |
| `GEO_CACHE_TTL_SECONDS` | `2592000` (30 days) | How long a geocoding result is reused before Signals asks the provider again |
| `GEO_RESOLVE_DAILY_CAP` | `5000` | The most provider calls per day for typed places in search requests, for example from a voice bot |
| `MARKERS_MAX_LIMIT` | `25000` | The most listings one map request can return (up to 100,000). Keep it above `VITE_MAP_MARKER_CAP` |

### Aggregator portal

The aggregator's registration forms have their own address search, with the same choice of provider.

| Setting | Default | What it does |
|---|---|---|
| `GOOGLE_MAPS_API_KEY` | empty | Browser key for Google address search in the forms. Empty means Photon |
| `PHOTON_URL` | public Photon | Address search server when there is no Google key |
| `geoCountry` (Helm value) | empty | Two-letter country code to limit suggestions to one country |

### Where to set them on a cloud deployment

On a deployment built with the [automation repository](https://github.com/Blue-Dots-Economy/bluedots-automation), the three Google keys go in the environment's `secrets.yaml`:

| Key in `secrets.yaml` | Becomes | Kind of key |
|---|---|---|
| `google_maps_api_key` | Signals `VITE_GOOGLE_MAPS_API_KEY` | Browser |
| `aggregator_google_maps_api_key` | Aggregator `GOOGLE_MAPS_API_KEY` | Browser |
| `google_geocoding_api_key` | Signals `GOOGLE_GEOCODING_API_KEY` | Server |

The map settings (`VITE_MAP_PROVIDER`, `VITE_MAP_MARKER_CAP` and the rest) go in `global-values.yaml` under `ui.runtimeConfig`. See [Configuration](/deploy/configure/configuration/) for where other values live.

## Set up Google Maps

1. **Create a Google Cloud project** at [console.cloud.google.com](https://console.cloud.google.com).
2. **Turn on billing and add a payment method.** Google will not serve these APIs without one, even if you stay inside the free allowance.
3. **Enable three APIs** under APIs & Services → Library: Maps JavaScript API, Places API (New) and Geocoding API.
4. **Create three API keys**, because a Google key accepts only one kind of restriction. Restrict each one as below.
5. **Set a daily quota on each API** (see [Control spending](#control-spending)).
6. **Put the keys in your settings**, set `VITE_MAP_PROVIDER=google-maps`, and restart.

| Key | Restrict it to these APIs | Restrict where it can be used from |
|---|---|---|
| Signals browser key | Maps JavaScript API, Places API (New) | Websites (HTTP referrers): `https://<each Signals host>/*` |
| Aggregator browser key | Maps JavaScript API, Places API (New) | Websites: `https://<aggregator host>/*` |
| Signals server key | Geocoding API | IP addresses: your cluster's outgoing (NAT gateway) IP addresses. On AWS there is one per availability zone; list all of them |

A browser key is always visible in the page source, so the website restriction is what stops someone else using it on your bill. If your cluster has no fixed outgoing IP address, for example nodes in public subnets, give it one before restricting the server key by IP.

To check it worked, type part of an address into a location field: suggestions should include small localities. The Google map shows a Map / Satellite switch and Google attribution at the bottom. Then open Google Maps Platform → Metrics in the console, which shows calls per API within a few minutes.

## What it costs

Google gives a free allowance each calendar month **for each API separately**, and charges only for calls above it. Every API Blue Dots uses is in Google's cheapest category (Essentials). Billing accounts with an Indian address and mostly Indian usage get the India price list automatically.

| | India price list | Standard price list |
|---|---|---|
| Free calls per API per month | 70,000 | 10,000 |
| Maps JavaScript (one call per map load), per 1,000 calls | US$ 2.10 | US$ 7.00 |
| Places Autocomplete, per 1,000 | US$ 0.85 | US$ 2.83 |
| Place Details, per 1,000 | US$ 1.50 | US$ 5.00 |
| Geocoding, per 1,000 | US$ 1.50 | US$ 5.00 |

India rates apply flat from 70,001 to 5 million calls a month and drop above that. Standard rates are for the first paid band and drop at higher volumes. Prices were checked against Google's [India](https://developers.google.com/maps/billing-and-pricing/pricing-india) and [standard](https://developers.google.com/maps/billing-and-pricing/pricing) price lists on 18 November 2026. Pricing pages and blog posts written before March 2025 describe a US$ 200 monthly credit that no longer exists.

### What uses each allowance

- **Map loads:** every time someone opens a page with the Google map, including visitors who never sign in. This is the line that grows with public traffic.
- **Address search:** about 5 autocomplete calls and 1 Place Details call for each address someone types. Blue Dots groups the keystrokes for one address into one billing session and asks only for the point and address parts, which keeps each call in the cheapest category.
- **Geocoding:** one call when a listing is saved with an address the cache has not seen in the last 30 days. Many listings share a locality, so calls are far fewer than listings.

### Measured usage on live instances

Six live Blue Dots instances, all on the Google setup and sharing one Google Cloud project, used this in 30 days (measured in September 2026):

| API | Calls in 30 days | Share of the India free allowance |
|---|---|---|
| Maps JavaScript | 3,239 | 4.6% |
| Places | 2,877 | 4.1% |
| Geocoding | 2,470 | 3.5% |

The cost was nothing. Each API used under 5% of its free allowance, so these instances could grow about 20 times before paying anything. They would also have stayed free on the standard price list.

### When you would start paying

These examples use the India price list.

| Monthly use | Map | Address search | Total per month |
|---|---|---|---|
| 20 times the instances above | US$ 0 | US$ 0 | **US$ 0** |
| 2 lakh (200,000) map loads, 50,000 addresses typed | US$ 273 | US$ 153 | **about US$ 426** |
| 5 lakh map loads, 50,000 addresses typed | US$ 903 | US$ 153 | **about US$ 1,056** |

The same examples on the standard price list cost about 4 to 5 times more. If you reach paid volumes, the map is usually the larger part of the bill. For running costs at a typical deployment size, see [Cost & Sizing](/about/cost-and-sizing/).

### Control spending

- **Set a daily quota on each API** under APIs & Services → (the API) → Quotas. This is the only hard limit: when the quota is reached, the API stops answering until the next day and nothing more is charged. With a 70,000 monthly allowance, about 2,300 calls a day keeps you inside it. The map or address search stops working for the rest of that day, so set the quota above your normal daily use, as a backstop.
- **Set a budget alert** under Billing → Budgets & alerts. A budget only sends an email; it does not stop usage or charges.
- **Restrict every key** as described in [Set up Google Maps](#set-up-google-maps).
- **Use separate keys per environment** (development, staging, production), so each has its own quota and its costs are easy to tell apart.

## How far the map scales

The map loads listings for the area on screen, separately for each participant type (for example seekers and job postings). `VITE_MAP_MARKER_CAP` sets how many it loads per type for one view. When an area holds more, the map shows "N+ in this area" and asks the person to zoom in. Nearby listings merge into numbered bubbles at every zoom level. A bubble whose listings all share one spot offers "View these N in the list".

The team tested the map with 5,000 to 300,000 listings per participant type (signals-dpg#896):

- Panning and zooming stayed smooth up to 2 lakh (200,000) listings per type.
- The first draw is the limit. On a low-end phone it took 4.7 seconds at 50,000 listings and 8.8 seconds at 1 lakh.
- Leaflet used 15–30% less memory than Google Maps for the same listings.

Based on these results, keep `VITE_MAP_MARKER_CAP` at or below 50,000 if many of your visitors use low-end phones. The automation template sets it to 24,999, just under the default `MARKERS_MAX_LIMIT` of 25,000. If you raise the cap to 25,000 or more, raise `MARKERS_MAX_LIMIT` above it too, or the map shows nothing.

Many listings share the same point, because addresses often resolve to the centre of a locality. Raising `VITE_MAP_CLUSTER_RADIUS_PX` merges more of them into fewer, larger bubbles; lowering it shows more separate pins.

## Privacy

- **Home addresses are never shown exactly.** When a private address is saved, Signals moves its map point by 100–250 metres before storing it. The same address always moves to the same point, so the pin does not drift when the listing is saved again. The true point is never stored.
- **Address search goes from the person's browser to the provider.** Whatever someone types into a location field is sent to Google or Photon to get suggestions.

## Provider terms to check

The terms of each provider limit what you may store and which map you may show it on. These are contract terms, not technical limits, so the software cannot enforce them. Read them before going live; this summary is not legal advice.

| Provider | Storing map points | Showing on another provider's map | Attribution |
|---|---|---|---|
| Google | Points from Places: up to 30 days. Points from Geocoding: up to 30 days, or longer only when each is kept for one user. Google place IDs may be kept | Not allowed | Google branding on the map |
| Mappls (MapmyIndia) | Restricted under the standard terms; get written terms for storage | Not allowed without written agreement | Mappls logo wherever its data is shown |
| OpenStreetMap data (Photon, Nominatim) | Allowed under the Open Database Licence | Allowed | "© OpenStreetMap contributors" |

Blue Dots stores one map point per listing and shows it on a public map to everyone, so the storage limits matter for any instance on Google. The project is reviewing how to meet Google's 30-day limit, for example by storing Google place IDs and refreshing points within 30 days ([signals-dpg#875](https://github.com/Blue-Dots-Economy/signals-dpg/issues/875)). Until that lands, take your own advice on whether the Google setup fits your use. The open setup (self-hosted OpenStreetMap tiles and Photon) has no storage limits.

## Related

- [Cost & Sizing](/about/cost-and-sizing/): running costs at a typical deployment size.
- [Configuration](/deploy/configure/configuration/): where other configuration values live.
- [Building Search Requests](/api/search-requests/): searching by distance and by typed place.
