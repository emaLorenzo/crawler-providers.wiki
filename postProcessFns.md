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
```js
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

## Options

### generateDescriptionFromMainDescription

  Sets as product description the content of the additional section that has set it's DESCRIPTION_PLACEMENT as MAIN.

  Assigning the string `generateDescriptionFromMainDescription` will execute the following code for the product.
```js
{
  const mainDescription = entity.additionalSections.find(
    e => e.description_placement === DESCRIPTION_PLACEMENT.MAIN,
  )
  if (mainDescription) {
    entity.description = htmlToText(mainDescription?.content, {
      selectors: [
        { selector: 'a', options: { ignoreHref: true } },
        { selector: 'img', format: 'skip' },
      ],
    })
  }
}
```