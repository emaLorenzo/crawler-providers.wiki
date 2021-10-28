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

Each option of the array could be composed of a `fnName` and it's `fnParams` or only a string indicating the function to be executed in case of not using any params.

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

  No params needed.

  It runs this snippet.
```js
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
```

### extractBulletsFromAdditionalSections

It takes the content of the additional sections, takes it's texts and adds them to the product bullets.

**fnParams:**

```js
{
  maxLength: number,
  filterRegexp?: string,
}
```

It runs this snippet.

```js
const {
  fnParams: { maxLength = Infinity, filterRegexp = '' },
} = postProcessFnObj
entity.bullets = [
  ...new Set([
    ...(entity.bullets || []),
    ...entity.additionalSections
      .map(section =>
        htmlToTextArray(section.content, {
          selectors: [
            { selector: 'a', options: { ignoreHref: true } },
            { selector: 'img', format: 'skip' },
          ],
        }),
      )
      .flat()
      .filter(
        bullet =>
          bullet.length < maxLength &&
          (!filterRegexp || !bullet.match(new RegExp(filterRegexp))),
      ),
  ]),
]
```

### extractBulletsFromAdjacentAdditionalSections

It adds the text content of the additional section with the DESCRIPTION_PLACEMENT property as ADJACENT to the bullets.

  No params needed.

  It runs this snippet.

```js
entity.bullets = [
  ...new Set([
    ...(entity.bullets || []),
    ...entity.additionalSections
      .filter(section => section.description_placement === DESCRIPTION_PLACEMENT.ADJACENT)
      .map(section =>
        htmlToTextArray(section.content, {
          selectors: [
            { selector: 'a', options: { ignoreHref: true } },
            { selector: 'img', format: 'skip' },
          ],
        }),
      )
      .flat(),
  ]),
]
```

### extractKeyValuePairsFromAdditionalSections

Adds key value pairs from the content of the additional sections. It accepts keys and values to filter.
 
**fnParams:**

```js
{
  filterLinesRegexp?: string[]
  filterKeys?: string[]
  filterValues?: string[]
  maxLength?: number
  maxKeyLength?: number
}
```

It runs this snippet.

```js
const {
  fnParams: {
    filterLinesRegexp = [],
    filterKeys = [],
    filterValues = [],
    maxLength = Infinity,
    maxKeyLength = Infinity,
  },
} = postProcessFnObj
const keyValuePairsArray: [string, string][] = []
entity.additionalSections
  .map(section =>
    htmlToTextArray(section.content, {
      selectors: [
        { selector: 'a', options: { ignoreHref: true } },
        { selector: 'img', format: 'skip' },
      ],
    }),
  )
  .flat()
  .forEach(bullet => {
    if (
      !filterLinesRegexp.some(filterLineRegexp =>
        bullet.match(new RegExp(filterLineRegexp)),
      )
    ) {
      let [key, ...value] = bullet.split(':')
      key = key.trim()
      value = value.join(':').trim()

      if (
        key &&
        key.length < maxKeyLength &&
        value &&
        value.length < maxLength &&
        !filterKeys.some(filterKey => key.match(new RegExp(filterKey))) &&
        !filterValues.some(filterValue => value.match(new RegExp(filterValue)))
      ) {
        keyValuePairsArray.push([key, value])
      }
    }
  })

entity.keyValuePairs = Object.fromEntries(keyValuePairsArray)
```

### extractVideosFromAdditionalSections

Finds into the content of the additional sections urls matching YouTube or Vimeo videos and it adds them to the product videos.

**fnParams:**

```js
{
  filterSectionsByName?: string[], // Filters sections with names matching any string in the array
  filterSectionByType?: DESCRIPTION_PLACEMENT[] // Filters sections of any type present in array (Example: [DESCRIPTION_PLACEMENT.MAIN])
}
```

It runs this snippet.

```js
const youtubeVideos = entity.additionalSections
  .map(s => s?.content?.replace(/\"|<|>/gim, '').match(youtubeRegex) || [])
  .flat()
  .filter(e => e !== '')
const vimeoVideos = entity.additionalSections
  .map(s => s?.content?.replace(/\"|<|>/gim, '').match(vimeoRegex) || [])
  .flat()
  .filter(e => e !== '')
entity.videos = [...new Set([...entity.videos, ...youtubeVideos, ...vimeoVideos])] 
```

### extractImagesFromAdditionalSections

Finds into the content of the additional sections urls matching images and it adds them to the product images.

**fnParams:**

```js
{
  filterSectionsByName?: string[], // Filters sections with names matching any string in the array
  filterSectionByType?: DESCRIPTION_PLACEMENT[] // Filters sections of any type present in array (Example: [DESCRIPTION_PLACEMENT.MAIN])
}
```

It runs this snippet.

```js
const HtmlRegexStrategy = getExtractorStrategy('images', 'htmlRegex')
const imageExtractorRegex = HtmlRegexStrategy.getRegex()
const images = entity.additionalSections
  .map(
    s =>
      s?.content?.match(
        new RegExp(imageExtractorRegex.source, imageExtractorRegex.flags),
      ) || [],
  )
  .flat()
  .filter(e => e !== '')

entity.images = [...new Set([...entity.images, ...images])]
```

### normalizeProduct

Removes `higherPrice` if it's not higher than `realPrice` and removes images and videos duplicated.

No params needed.

It runs this snippet.

```js
if (entity.realPrice === entity.higherPrice || entity.realPrice > entity.higherPrice) {
  delete entity.higherPrice
}
entity.videos = [...new Set(entity.videos || [])]
entity.images = [...new Set(entity.images || [])]
```

### deduplicateImages

Removes images duplicated.

No params needed.

It runs this snippet.

```js
entity.images = [...new Set(entity.images || [])]
```

### deduplicateVideos

Removes videos duplicated.

No params needed.

It runs this snippet.

```js
entity.videos = [...new Set(entity.videos || [])]
```

### populateSizeAndColor

Check if color and sizes are set in `options` and adds it to the corresponding `color` and `size` field. It can also check on `keyValuePairs` and populate `options` if it wasn't.

**fnParams:**
```
{
  colorKeys?: string[];
  sizeKeys?: string[];
  getFromKeyValuePairs?: boolean
}
```
It runs this snippet.

```js
const {
  fnParams: {
    colorKeys = ['Color', 'color'],
    sizeKeys = ['Size', 'size'],
    getFromKeyValuePairs = false,
  },
} = postProcessFnObj

const getColorAndSizeFromObjectByKeys = object => {
  const res: { color?: string; size?: string } = {}
  Object.entries(object || {}).forEach(([key, value]) => {
    if (colorKeys.includes(key) && value) {
      res.color = value as string
    }
    if (sizeKeys.includes(key) && value) {
      res.size = value as string
    }
  })
  return res
}

const possibleSources = [entity.options]
if (getFromKeyValuePairs && entity.keyValuePairs) {
  if (Array.isArray(entity.keyValuePairs)) {
    possibleSources.push(
      entity.keyValuePairs.reduce((acc, data) => {
        return { ...acc, ...data }
      }, {}),
    )
  } else {
    possibleSources.push(entity.keyValuePairs)
  }
}

const { color, size } = possibleSources
  .map(obj => getColorAndSizeFromObjectByKeys(obj))
  .reduce((acc, res) => {
    return { ...res, ...acc }
  }, {})

if (color && !entity.color) {
  // If we didn't catch the color in the options but we got it in other sources, we want to include it to the options object
  if (!entity.options) {
    entity.options = { color }
  } else if (!Object.keys(entity.options).some(key => colorKeys.includes(key))) {
    entity.options = { color, ...entity.options }
  }
  entity.color = color
}
if (size && !entity.size) {
  // If we didn't catch the size in the options but we got it in other sources, we want to include it to the options object
  if (!entity.options) {
    entity.options = { size }
  } else if (!Object.keys(entity.options).some(key => sizeKeys.includes(key))) {
    entity.options = { size, ...entity.options }
  }
  entity.size = size
}
```

### assureMainDescription

Takes an array of `headerKeys` and finds the additionalSections that it's name matches any of the `headerKeys` provided. Those sections will be the fallback in case no `DESCRIPTION.MAIN` is assigned.

**fnParams:**
```
{
  headerKeys: string[]
}
```

It runs this snippet.

```js
const {
  fnParams: { headerKeys = [] },
} = postProcessFnObj
const mainDescription = entity.additionalSections.find(
  e => e.description_placement === DESCRIPTION_PLACEMENT.MAIN,
)
if (!mainDescription) {
  for (const header of headerKeys) {
    const section = entity.additionalSections.find(e => e.name === header)
    if (section) {
      section.description_placement = DESCRIPTION_PLACEMENT.MAIN
      break
    }
  }
}
```

### keepOnlyFirstMainDescription

Checks if there is more than one additional section with `DESCRIPTION_PLACEMENT.MAIN` and if so, converts it to `DESCRIPTION_PLACEMENT.ADJACENT`.

No params needed.

It runs this snippet.

```js
let alreadyMain = false
entity.additionalSections.forEach(e => {
  if (e.description_placement === DESCRIPTION_PLACEMENT.MAIN) {
    if (alreadyMain) {
      e.description_placement = DESCRIPTION_PLACEMENT.ADJACENT
    }
    if (!alreadyMain) {
      alreadyMain = true
    }
  }
})
```