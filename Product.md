
### Mapping site info to values
Let's suppose our provider is [altardstate](https://www.altardstate.com).
We will need urls to scrape, as we will [see on the guide later](#), we will have a `urls.yml` file with the urls to scrape from our provider. One of the urls could be like [this one](https://www.altardstate.com/as/clothing/outerwear/coats-%2B-jackets/adelia-jacket/000787_FL21A980-F21-0012.html), lets analice how could we take the information.


Let's split the information in two parts, the information that keeps the same when you change the options like color or sizes and the ones that changes when you select an option. For example, the title of the product will still the same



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