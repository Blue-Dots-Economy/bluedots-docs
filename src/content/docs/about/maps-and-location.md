---
title: Maps and Location
description: The choices a programme makes about maps and address search for Blue Dots, what each option costs, how many listings the map can show, and the provider terms to clear before going live.
---

Blue Dots shows blue dots on a map, so people can find what is near them. This page helps the implementation in-charge and the programme management unit (PMU) choose a map provider, plan the budget for it, and clear its terms. The settings that the system integrator (SI) applies are in [Maps & Address Search](/deploy/configure/maps/).

## What location is used for

Location is used in three places:

- **The map.** Visitors see blue dots on a map and zoom into their area.
- **Address search.** When someone types an address into a form, the form suggests matching places as they type.
- **Placing a listing.** When a listing is saved, Blue Dots turns its address into a point on the map.

The same provider usually does all three. The choice of provider affects address quality, cost and the legal terms you agree to.

## The options

| Option | Address quality in India | Cost | Fit |
|---|---|---|---|
| **Free default** (Leaflet map with OpenStreetMap, Photon address search) | Weak. Misses many localities and partial addresses | Free | Demos, training and small trials only. Its public servers are meant for light use and can block heavy traffic |
| **Google Maps** | Strong | Free up to a monthly allowance, then charged per use | Most production instances. All live instances use it today |
| **Self-hosted open maps** (your own OpenStreetMap map and Photon server) | Weaker than Google | Hosting cost only | Programmes that must keep every location with no provider limits. Your own address search works today; using your own map server needs a small change in Blue Dots |
| **Mappls (MapmyIndia)** | Strong | Price on request | Programmes that need an Indian provider. India only. Needs Mappls to enable coordinates on the account and a commercial agreement for keeping map points (see below) |

Our recommendation is Google Maps for a public instance, or Mappls where the programme needs an Indian provider. Use the free default for trials, and plan for self-hosted open maps if the provider terms below do not fit your programme.

## What Google Maps costs

Google gives a free allowance every calendar month, counted separately for map views, address search and placing listings. You pay only for use above it. A Google account with a payment method is needed even if you never pass the free allowance.

| | India price list | Standard price list |
|---|---|---|
| Free uses of each service per month | 70,000 | 10,000 |
| Map, per 1,000 map views | US$ 2.10 | US$ 7.00 |
| Address suggestions, per 1,000 | US$ 0.85 | US$ 2.83 |
| Address details, per 1,000 | US$ 1.50 | US$ 5.00 |
| Placing a listing (geocoding), per 1,000 | US$ 1.50 | US$ 5.00 |

The India price list applies on its own to Google accounts with an Indian billing address and mostly Indian use. Its rates hold up to 50 lakh (5 million) uses a month and fall above that. Prices were checked against Google's [India](https://developers.google.com/maps/billing-and-pricing/pricing-india) and [standard](https://developers.google.com/maps/billing-and-pricing/pricing) price lists on 18 November 2026. Older articles describe a US$ 200 monthly credit, which Google withdrew in March 2025.

### What live instances use

Seven Blue Dots instances on Google Maps (four live, two for user testing and one for development) used this in the 30 days to 29 November 2026. They share one Google account.

| Service | Uses in 30 days | Share of the India free allowance |
|---|---|---|
| Address search | 21,260 | about 30% at most |
| Map views | 1,995 | 2.9% |
| Placing listings | 1,068 | 1.5% |

They paid nothing. Address search is the busiest service, because each address typed makes several requests. Google counts address suggestions and address details separately, each with its own allowance, so its real share is lower than 30%. Map views and placing listings used under 3%. On the standard price list, address search would pass the 10,000 free uses and cost a few tens of dollars a month.

### When you would start paying

These examples use the India price list. Each address typed counts as about 5 address suggestions and 1 address details lookup.

| Monthly use | Map | Address search | Total per month |
|---|---|---|---|
| 3 times the live instances above | US$ 0 | US$ 0 | **US$ 0** |
| 2 lakh (200,000) map views, 50,000 addresses typed | US$ 273 | US$ 153 | **about US$ 426** |
| 5 lakh map views, 50,000 addresses typed | US$ 903 | US$ 153 | **about US$ 1,056** |

The map grows with public visitors, including people who never sign in, so it is usually the larger part of the bill. On the standard price list the same examples cost 4 to 5 times more. Running costs at a typical deployment size are on [Cost & Sizing](/about/cost-and-sizing/).

### Keeping spending under control

Google has no automatic spending cap. A budget in Google only sends an email after money is spent. The real limit is a daily usage limit on each service, which the SI sets. When it is reached, the map or address search stops working until the next day. Agree that limit with the SI before going live, set above normal daily use.

## What Mappls costs

Mappls prices on request, through MapmyIndia's sales team. Points to clear with them:

- **What counts as a transaction.** Mappls counts one each time results are fetched. Address search and finding the point of a picked address are counted separately, so one address typed costs several suggestion transactions plus one point lookup.
- **Keeping map points.** Blue Dots stores one point for each listing. MapmyIndia does not allow storing its results without a commercial agreement, so include this in the agreement.
- **Account settings.** Coordinates are not on by default, and the dark-mode map style is enabled per account. Ask for both when you request the keys.

Mappls needs two keys: one for the browser and one for the server. The SI sets them up as described in [Set up Mappls](/deploy/configure/maps/#set-up-mappls).

## How many listings the map can show

The map has been tested with far more listings than any live instance holds today. It stays smooth to move and zoom, but it draws more slowly the first time on low-end phones. The SI sets how many listings load at once, and when an area has more, the map asks the visitor to zoom in. The test results are in [How far the map scales](/deploy/configure/maps/#how-far-the-map-scales).

## Privacy

- **Home addresses are never shown exactly.** Blue Dots moves the map point of a private address by 100 to 250 metres before storing it. The exact point is never stored.
- **Typed addresses go to the provider.** Whatever someone types into a location field is sent to Google, Mappls or Photon to get suggestions. Mention this in your privacy notice.

## Provider terms to clear

Each provider's terms limit what you may keep and which map you may show it on. The software cannot enforce these terms, so the programme must accept them. This summary is not legal advice; ask your legal team to read the terms before going live.

| Provider | Keeping map points | Showing on another provider's map | Credit to show |
|---|---|---|---|
| [Google](https://cloud.google.com/maps-platform/terms/maps-service-terms) | Up to 30 days, or longer only when each point is kept for one user | Not allowed | Google branding on the map |
| [Mappls](https://about.mappls.com/api/terms-&-conditions) | Not allowed without a commercial agreement | Not allowed without written agreement | "Powered by Mappls" wherever its data appears (Blue Dots shows it on the map and under address suggestions) |
| OpenStreetMap (self-hosted) | Allowed under the Open Database Licence | Allowed | "© OpenStreetMap contributors" |

Blue Dots keeps one map point for each listing and shows it on a public map to everyone, so Google's 30-day limit matters for every instance on Google. The project is reviewing how to meet it, for example by keeping Google's place identifier and refreshing the point within 30 days ([signals-dpg#875](https://github.com/Blue-Dots-Economy/signals-dpg/issues/875)). Until that lands, your legal team should decide whether the Google option fits your programme. Self-hosted open maps have no such limit.

## Decisions to make before going live

1. Which provider the instance uses: Google, Mappls, self-hosted open maps, or the free default for a trial only.
2. Who owns the Google or Mappls account and its billing, and the usage limits.
3. Whether your legal team accepts the provider's terms on keeping map points.
4. Where the map opens and which country address search is limited to.
