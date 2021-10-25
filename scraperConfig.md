```
sectionSelector?: string
postNavigateFns?: (checkNotFound | autoScroll | customFunction) []
preProcessFn?: shopifyJson | clearExtraHeaders | (request, page, config) => {}
postProcessFns?: (generateDescriptionFromMainDescription | extractBulletsFromAdditionalSections | extractBulletsFromAdjacentAdditionalSections | extractKeyValuePairsFromAdditionalSections | extractVideosFromAdditionalSections | extractImagesFromAdditionalSections | normalizeProduct | deduplicateImages | deduplicateVideos | populateSizeAndColor | assureMainDescription | keepOnlyFirstMainDescription) [].
variantsExtractor?: default | abersonexhibits | novica | ustadium | ufcstore | abersonexhibits | kidizen | mylashbag | kidizen | mylashbag | opensky | everythingbutwater | teespring | chalkcouture | vminnovations | wanderbeauty | shopakira | mobstub | hudabeauty | twobirch | wix | shopmoment | persol | snapsupplements |cashaam | thehorsemafia | rvca | ibmWebsphereCommerce | merchbar | xkglow | bigcommerce | urbanoutfitters | cookieskids | zarahome | adoreme | michaelkors | nike | LivingSpaces | kobo
propertiesExtractors: { [key: string]: TExtractor | TExtractor[] }
```