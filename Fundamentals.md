This guide will walk you through the process of creating a scraper that collects always the same information for the different urls of a webpage and creates a normalized product for each. We call each page to be scraped a **provider**. Each product url could contain different variations of the product, for example it could contain buttons to change the color or size. We call each of this a **variant** of the product. Our end goal is _to create a product for each posible variants combination of a provider_.

By the way, this are the pieces of information that composes a **product**.
```
  id: string
  title: string
  subTitle?: string
  url: string
  metadata: TProductMetadata = {}
  images: string[] = []
  videos: string[] = []
  description?: string
  additionalSections: IDescriptionSection[] = []
  currency?: string
  sku?: string
  brand?: string
  subBrand?: string
  size?: string
  realPrice?: number
  higherPrice?: number
  availability?: boolean
  itemGroupId?: string
  color?: string
  options?: { [key: string]: string }
  gender?: string
  breadcrumbs?: string[]
  ageGroup?: string
  bullets: string[] = []
  keyValuePairs?: { [key: string]: string }
  sizeChartHtml?: string
  sizeChartUrls?: string[]
  sizeChartTitles?: string[]
  sizeChartData?: string[] | { [key: string]: any }
```









<h2 id="scraper-structure">Scraper structure</h2>

The scraperConfig object exported by your config file consists of different configurations. 

We could separate those in 3 sections:

- [General configuration](#general-configuration)
- [Variants Strategy](#variants-strategy)
- [Extractors](#extractors)

<h3 id="general-configuration"> General configuration </h3>

This are configs related to the whole scraper.

`sectionSelector`:  

Selector of context in which all the other extractors will be executed. You should add here the minimum selector that wraps all the other info that you will collect later. If the provider's page includes a comments section, or related products for example, you should avoid adding it. 

Type: String.

Optional: true.

Example:  

```jsx
sectionSelector: ".container"
```

`postNavigateFns`:

Array of functions to be executed right after navigating to the url to be scraped. Use this to manipulate the DOM before extracting any data, check if the page is available, or even to send custom data to the extractors to be executed later.

Type: ({ fnName: string, fnParams: object } | string)[].

Optional: true.

Example: 

```jsx
postNavigateFns: [
    {
      fnName: 'checkNotFound',
      fnParams: {
        strategy: 'statusCode',
      },
    },
  ],
```

`postProcessFns`:

Example:

```jsx
postProcessFns: [
  {
     fnName: 'extractBulletsFromAdditionalSections',
     fnParams: {maxLength: 1000, filterRegexp: '[*]'}
  },
  'generateDescriptionFromMainDescription',
  'populateSizeAndColor',
  'deduplicateImages',
  'deduplicateVideos',
]
```

<h3 id="variants-strategy">Variants strategy</h3>
<h3 id="extractors">Extractors</h3>

[watch this repo](https://github.com/user/repository/subscription)