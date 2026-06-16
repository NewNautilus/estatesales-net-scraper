[Estatesales Net Scraper](https://apify.com/lexis-solutions/estatesales-net-scraper?fpr=data)

![banner](https://images.apifyusercontent.com/YglNXwb6YeSrdA24-E9wG8j8JnBVq__3RwF_rMspei0/w:1800/cb:1/aHR0cHM6Ly9pLmltZ3VyLmNvbS8weG5FQld6LnBuZw.webp)

EstateSales.net (estatesales.net) is a US marketplace for estate sales and marketplace listings. This actor collects structured sale detail data from list URLs and direct detail URLs.

## Introduction

The EstateSales.net scraper starts from list or detail URLs. For list URLs, it follows the site result flow, paginates when applicable, and collects sale detail records. For detail URLs, it extracts the listing ID from the URL and fetches the item directly.

## Use Cases

- **Lead generation**: Build structured datasets of estate sale and marketplace listings.
- **Market monitoring**: Track newly published sales, featured listings, and seller activity.
- **Competitive research**: Compare organizers, sale types, locations, and publishing cadence.
- **Analytics pipelines**: Feed BI tools, dashboards, and internal data workflows.

## Input

Provide the following fields:

- `startUrls` (array, required): EstateSales.net list URLs or detail URLs.
- `maxItems` (integer, optional): Maximum number of detail items to extract per original start URL.
- `proxyConfiguration` (object, optional): Apify proxy settings.

Notes:

- List URLs such as `/DC/Washington/20002` or similar search flows are supported.
- Detail URLs such as `/MD/Bethesda/20817/marketplace/77359` are supported directly.
- `maxItems` is enforced per original start URL.

## Input Examples

**1) Start URLs**

```
{
  "startUrls": [
    {
      "url": "https://www.estatesales.net/DC/Washington/20002"
    },
    {
      "url": "https://www.estatesales.net/MD/Bethesda/20817/marketplace/77359"
    }
  ],
  "maxItems": 10,
  "proxyConfiguration": {
    "useApifyProxy": true
  }
}
```

## Output

Each dataset item contains fields like:

```
{
  "id": "77359",
  "orgId": 119171,
  "name": "Treasures on Beech Avenue",
  "saleType": "Marketplace",
  "isMarketplaceSale": true,
  "url": "https://www.estatesales.net/MD/Bethesda/20817/marketplace/77359",
  "address": null,
  "city": "Bethesda",
  "state": "MD",
  "zipCode": "20817",
  "latitude": 38.998,
  "longitude": -77.137,
  "companyName": "Example Company",
  "companyWebsite": null,
  "companyPageUrl": "https://www.estatesales.net/companies/MD/Bethesda/20817/119171",
  "companyLogoUrl": null,
  "phoneNumbers": [],
  "terms": null,
  "descriptionHtml": "<p>Example description</p>",
  "pictureCount": 5,
  "mainImageUrl": "https://picturescdn.estatesales.net/example.jpg",
  "firstPublishedAt": "2026-04-06T10:00:00Z",
  "firstStartAt": "2026-04-07T13:00:00Z",
  "lastEndAt": "2026-04-07T20:00:00Z",
  "showAddressAfter": null,
  "dates": [],
  "isPublished": true,
  "isLocallyFeatured": false,
  "isRegionallyFeaturedThisWeek": false,
  "isNationallyFeaturedThisWeek": false,
  "postalCodeId": 1234,
  "primaryMetroAreaId": 567
}
```

The scraper stops when `maxItems` is reached per original start URL or when no more result items are available.

## Why use the EstateSales.net Scraper?

- **Supports both entry points**: Works with list URLs and direct detail URLs.
- **Structured output**: Returns normalized JSON records ready for analysis.
- **Per-URL limits**: `maxItems` is enforced per original source URL.
- **Stable collection flow**: Handles list and detail pages in a way that fits the site structure.
- **Easy to use**: Designed to fit standard Apify actor input and output flows.

## FAQ

- **Can I start from a detail URL?**

Yes. Detail URLs are supported directly.
- **Can I start from a list URL?**

Yes. The actor follows the list flow and processes result items from there.
- **How many items can it extract?**

Controlled by `maxItems` per source URL.
- **Do I need proxies?**

Proxies are recommended for larger runs and better stability.
- **What if EstateSales.net changes their website structure?**

The actor may require updates to keep extraction stable.

## Need to scrape other marketplaces?

Check out our other scrapers:

- [Napaonline](https://apify.com/lexis-solutions/napaonline-scraper).
- [AutoZone](https://apify.com/lexis-solutions/auto-zone-com).
- [CARFAX](https://apify.com/lexis-solutions/carfax-com).
- [CarGurus](https://apify.com/lexis-solutions/cargurus-com).
- [Pararius](https://apify.com/lexis-solutions/pararius).
- [HouseSigma](https://apify.com/lexis-solutions/housesigma).
- [Immovlan](https://apify.com/lexis-solutions/immovlan).

---

**Need help or want a custom solution?**

Lexis Solutions is a certified Apify Partner. We can help with custom data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions).

## Support Our Work

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to.

## Image Credit

Image credit: [estatesales.net](https://www.estatesales.net/).