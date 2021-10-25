Strategy used for extracting variants. Each strategy works specifically for a provider. Some data could be passed down to the [`propertiesExtractors`](./propertiesExtractors) and be used in the `extractorParams` as `strategy: 'customData'`.

> 💡 It's highly recommended to check if the scraper you're making is on the list, if so you should use it's strategy. If it's not on the list and you need to create a variantExtractor please add your extractor to this docs.

Type: [`default`](#`default`) | [`abersonexhibits`](#abersonexhibits) | [`novica`](#novica) | [`ustadium`](#ustadium) | [`ufcstore`](#ufcstore) | [`abersonexhibits`](#abersonexhibits) | [`kidizen`](#kidizen) | [`mylashbag`](#mylashbag) | [`kidizen`](#kidizen) | [`mylashbag`](#mylashbag) | [`opensky`](#opensky) | [`everythingbutwater`](#everythingbutwater) | [`teespring`](#teespring) | [`chalkcouture`](#chalkcouture) | [`vminnovations`](#vminnovations) | [`wanderbeauty`](#wanderbeauty) | [`shopakira`](#shopakira) | [`mobstub`](#mobstub) | [`hudabeauty`](#hudabeauty) | [`twobirch`](#twobirch) | [`wix`](#wix) | [`shopmoment`](#shopmoment) | [`persol`](#persol) | [`snapsupplements`](#snapsupplements) |[`cashaam`](#cashaam) | [`thehorsemafia`](#thehorsemafia) | [`rvca`](#rvca) | [`ibmWebsphereCommerce`](#ibmWebsphereCommerce) |
[`merchbar`](#merchbar) | [`xkglow`](#xkglow) | [`bigcommerce`](#bigcommerce) | [`urbanoutfitters`](#urbanoutfitters) | [`cookieskids`](#cookieskids) | [`zarahome`](#zarahome) | [`adoreme`](#adoreme) | [`michaelkors`](#michaelkors) | [`nike`](#nike) | [`LivingSpaces`](#LivingSpaces) | [`kobo`](#kobo) | [].

Use:

Inside your [`scraperConfig`](./scraperConfig) place selected strategy:
```js
variantsExtractor: {
  strategy: 'default'
}
```

### default
Use the default strategy when:
* The provider site doesn't have any variants: 
  
  Sites of products that don't have options like colors or sizes.
  Example: [cut](https://buy.cut.com/collections/games/products/truth-or-drink-sin-expansion).

* The variants change the url:

  If every time you select a variant, for example a color, the url changes you can use this strategy. That's because it will generate a different product for each url. So if the product have 3 different colors, it will scrape 3 different urls later.
  Example: [alphaindustries](https://www.alphaindustries.com/collections/men-best-sellers/products/mjm21000c1-ma-1-bomber-jacket-heritage-m?variant=32275791118391).