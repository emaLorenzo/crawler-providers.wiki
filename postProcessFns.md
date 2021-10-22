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

Each option of the array could be composed of a `fnName` and it's `fnParams` or only a string indicating the function to be executed.

For example:
```
{
  fnName: 'populateSizeAndColor',
  fnParams: {
    colorKeys: ['Color', 'color', 'Color Family'],
  },
},
```
or just

`
"deduplicateImages"
`