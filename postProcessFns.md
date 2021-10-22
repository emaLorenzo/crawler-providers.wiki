Type: [`generateDescriptionFromMainDescription`](#generateDescriptionFromMainDescription) |
  [`extractBulletsFromAdditionalSections`](#extractBulletsFromAdditionalSections) |
  [`extractBulletsFromAdjacentAdditionalSections`](#extractBulletsFromAdjacentAdditionalSections) |
  [`extractKeyValuePairsFromAdditionalSections`](#extractKeyValuePairsFromAdditionalSections) |
  [`extractVideosFromAdditionalSections`](#extractVideosFromAdditionalSections) |
  [`extractImagesFromAdditionalSections`](#extractImagesFromAdditionalSections) |
  [`normalizeProduct`](#normalizeProduct) |
  [`deduplicateImages`](#deduplicateImages) |
  [`deduplicateVideos`](#deduplicateVideos) |
  [`populateSizeAndColor`](#populateSizeAndColor) |
  [`assureMainDescription`](#assureMainDescription) |
  [`keepOnlyFirstMainDescription`](#keepOnlyFirstMainDescription) [].

Array of functions to be executed after the extractors finished scraping. This functions are useful to present the data in the way it's expected, for example, to delete duplicated images and videos or to extract bullets from additional sections.