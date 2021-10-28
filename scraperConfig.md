Object used to define how to scrape the [Product](./Product) fields for a specific provider.

https://www.loom.com/share/9b88eecae2d8466eb38f054ed2b15135

<big><pre>
[sectionSelector?](./The-scraper-config#-general-configuration): string
[postNavigateFns?](./postNavigateFns): (checkNotFound | autoScroll | customFunction) []
[preProcessFn?](./preProcessFn): shopifyJson | clearExtraHeaders | (request, page, config) => {}
[postProcessFns?](./postProcessFns): (generateDescriptionFromMainDescription | extractBulletsFromAdditionalSections | extractBulletsFromAdjacentAdditionalSections | extractKeyValuePairsFromAdditionalSections | extractVideosFromAdditionalSections | extractImagesFromAdditionalSections | normalizeProduct | deduplicateImages | deduplicateVideos | populateSizeAndColor | assureMainDescription | keepOnlyFirstMainDescription) [].
[variantsExtractor?](./variantsExtractor): default | abersonexhibits | novica | ustadium | ufcstore | abersonexhibits | kidizen | mylashbag | kidizen | mylashbag | opensky | everythingbutwater | teespring | chalkcouture | vminnovations | wanderbeauty | shopakira | mobstub | hudabeauty | twobirch | wix | shopmoment | persol | snapsupplements |cashaam | thehorsemafia | rvca | ibmWebsphereCommerce | merchbar | xkglow | bigcommerce | urbanoutfitters | cookieskids | zarahome | adoreme | michaelkors | nike | LivingSpaces | kobo
[propertiesExtractors](./propertiesExtractors): { [key: string]: TExtractor | TExtractor[] }
</pre></big>

## Flow diagram
Take a look at the simplified flow diagram of the execution of the scraperConfig file
![Scraper config flow diagram](./images/scraperConfig-flow.png)