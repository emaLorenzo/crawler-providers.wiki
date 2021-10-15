## Mision

The idea of the extractors is to make the extraction of data from different sources as generic and abstract as possible to reuse code, normalize the results of the scrapers, and facilitate the development of new scrapers.

## Using the Extractors

### GeneralScraper Config

The generalScraper can be configured using a JSON, one of the things to configure is `propertiesExtractors` where the different product properties are the keys of the object and the value of each property is an object or an array of objects that represents an extractor

An example of an extractor configuration:

```javascript
{
  extractorType: "text",
  extractorParams: {
    strategy: 'selectorAttribute',
    attribute: 'textContent',
    unique: true
    postProcess: [
      (text, {input, config}) => `${text}.`
    ]
    preProcess: [
      async (input, config) => {
        await input.page.evaluate(()=> {
          document.querySelector('#some-selector').click()
        })
      }
    ]
  },
  validation: {
    mandatory: false
  }
}
```

There are some things that almost all the extractors have in common:

- **`extractorType`**: is always required should be a valid extractor type
- **`validation.mandatory`**: is optional and if its `true` the result should exist and depending on the extractors other checks may apply.

- **`extractorParams.strategy`**: is almost always present, should correspond to a valid strategy of the selected `extractorType`. If it's not necessary is because the `extractorType` only have a `"default"` strategy

- **`extractorParams.strategy`**: is almost always present, should correspond to a strategy of the selected `extractorType`

- **`extractorParams.postProcess`**: this attribute is optional and consists of an array of functions to modify the obtained result by the provider. **The last postProcess function of the array should return the expected return type of the extractor**. The functions receive 2 parameters:
  - `result`: the obtained result of the extractor or the last postProcessFn result
  - `data.input`: Depending on the extractor input the object could contain: `windowObject`, `pageData`, `page`, `customData`.
  - `data.config`: Object that contains the configuration of the extractor.

* **`extractorParams.preProcess`**: optional attribute, consists of an array of functions to execute before the extractor starts to get data. It receives 2 parameters: `input` and `config` (explained in `extractorParams.postProcess`)

The rest of the attributes inside `extractorParams` are attributes to configure the extractors to work as expected.
In the example: `unique:true` indicates that the text obtained from the `selector`'s `attribute` should only correspond to the first element that matches the selector (in this case internally uses `document.querySelector`)

## Extractors Types and their Strategies

### Additional Sections ( "`additionalSections`")

_Return type:_

```typescript
// Array of:
Array<{
  name: string
  content: string
  description_placement: 'MAIN_DESCRIPTION' |
    'ADJACENT_DESCRIPTION' |
    'DISTANT_DESCRIPTION'
}>
```

These extractors are specific to get the additionalSections of a product

#### Accordions (`"accordions"`)

_Use case example:_
![Accordions Example](https://static.remotasks.com/uploads/flamingo/scrapers/docs/extractors/accordions.gif)

_Parameters:_

```typescript
{
  headersSelector: string | string[]
  contentSelector: string | string[]
  defaultDescriptionPlacement?: 'MAIN_DESCRIPTION' | 'ADJACENT_DESCRIPTION' | 'DISTANT_DESCRIPTION'
  descriptionPlacements?: {
    main?: string[]
    adjacent?: string[]
    distant?: string[]
  }
  filteredSections?: string[]
}
```

- **`headersSelector`**: Selector or array of selectors to get headers texts (from elements `textContent`).
- **`contentSelector`**: Selector or array of selectors to get content of sections as HTML (from elements `outerHTML`).
- **`descriptionPlacements`**: _Optional_. Object to specify the description placement of any obtained section. The sections are matched if the string in the array is included in their header title.
- **`defaultDescriptionPlacement`**: _Optional_. Default description placement to use in sections not specified in `descriptionPlacement`
- **`filteredSections`**: _Optional_. An array of strings to filter sections by header title. If the header title match any `RegExp(string)` of the array is not returned.

#### Custom Data (`customData`)

If additionalSections data was previously obtained using a variant extractor, use this strategy to get the sections from the `customData` object.

_Parameters:_

```typescript
{
  header?: string
  headerPath?: string
  contentPath: string
  descriptionPlacement?: 'MAIN_DESCRIPTION' | 'ADJACENT_DESCRIPTION' | 'DISTANT_DESCRIPTION'
}
```

- **`header`**: _Required if `headerPath` is not defined._ Hardcoded title of the section.
- **`headerPath`**: _Required if `header` is not defined._ Path inside the `customData` to get header text.
- **`contentPath`**: Path inside the `customData` to get section content
- **`descriptionPlacement`**: _Optional_. Description placement to use in section. Default: `ADJACENT_DESCRIPTION`

#### Selector (`selector`)

Get an additionalSection from the dom using selectors

_Parameters:_

```typescript
{
  header?: string
  headerSelector?: string
  headerSelectorUnique?: boolean
  headerSelectorJoinCharacter?: string
  contentSelector: string
  contentSelectorUnique?: boolean
  contentSelectorJoinCharacter?: string
  descriptionPlacement?: IDescriptionSection['description_placement']
}
```

- **`header`**: _Required if `headerSelector` is not defined._ Hardcoded title of the section.
- **`headerSelector`**: _Required if `header` is not defined._ Selector to get headers texts (from element/s `innerText`).
- **`contentSelector`**: Selector to get content HTMLs (from element/s `outerHTML`).
- **`descriptionPlacement`**: _Optional_. Description placement to use in section. Default: `ADJACENT_DESCRIPTION`
- **`headerSelectorUnique`**: _Optional. Default: `true`_. Indicates if text obtained in `headerSelector` should be obtained from a unique element or all matching elements.
- **`contentSelectorUnique`**: _Optional. Default: `true`_. Same as `headerSelectorUnique` but for the content HTMLs.
- **`headerSelectorJoinCharacter`**: _Optional. Default: `' '`_. If `headerSelectorUnique` is true this attribute allows changing the join character of the resulting texts.
- **`contentSelectorJoinCharacter`**: _Optional. Default: `' '`_. Same as `headerSelectorJoinCharacter` but applies for the `contentSelectorUnique`.

### Array ( "`array`")

_Return type: `string[]`_

#### Regex (`regex`)

Get an array of strings matching a regex

_Parameters:_

```typescript
{
  regex: RegExp
}
```

- **`regex`**: _Required if `headerSelector` is not defined._ Hardcoded title of the section.

#### Selector Attribute (`selectorAttribute`)

Get an array of strings from elements matching a selector

```typescript
{
  selector: string
  attribute: string
  maxLength?: number
  filter?: string[]
}
```

- **`selector`**: _Required._ Selector of the elements where the text is extracted.
- **`attribute`**: _Required._ Attribute from where the text is extracted in the element. Can be an actual attribute obtained using `element.getAttribute()` or a property such as `textContent`, `outerHTML`, `innerHTML`, `innerText`, etc.
- **`maxLength`**: _Optional._ Filters the string of the array if they are longer than the indicated amount of characters.
- **`filter`**: _Optional._ Remove elements of the array that matches one of the strings of this array. _Strings of the array are converted to a RegExp (`new RegExp(string)`) to check if they match_

#### Selector OuterHTML (`selectorOuterHTML`)

Same as **Selector Attribute** but using attribute `outerHTML`

```typescript
{
  selector: string
  maxLength?: number
  filter?: string[]
}
```

- **`selector`**: _Required._ Selector of the elements where the text is extracted.
- **`maxLength`**: _Optional._ Filters the string of the array if they are longer than the indicated amount of characters.
- **`filter`**: _Optional._ Remove elements of the array that matches one of the strings of this array. _Strings of the array are converted to a RegExp (`new RegExp(string)`) to check if they match_

#### Selector Text Content (`selectorTextContent`)

Same as **Selector Attribute** but using attribute `textContent`

```typescript
{
  selector: string
  maxLength?: number
  filter?: string[]
}
```

- **`selector`**: _Required._ Selector of the elements where the text is extracted.
- **`maxLength`**: _Optional._ Filters the string of the array if they are longer than the indicated amount of characters.
- **`filter`**: _Optional._ Remove elements of the array that matches one of the strings of this array. _Strings of the array are converted to a RegExp (`new RegExp(string)`) to check if they match._

#### Window Object (`windowObject`)

Get an array from the object `window` of the Browser

```typescript
{
  path: string
}
```

- **`path`**: _Required._ Path from where the result should be found, from `window`. \_Example: `"product.images"` to get data in `window.product.images`.

#### Custom Data (`customData`)

Get an array from `customData`.

```typescript
{
  path: string
}
```

- **`path`**: _Required._ Path from where the result should be find, from `customData`. \_Example: `"products[0].images"` to get data in `customData.products[0].images`.

#### Page Data (`pageData`)

Get an array from `pageData`.

```typescript
{
  path: string
}
```

- **`path`**: _Required._ Path from where the result should be found, from `pageData`. \_Example: `"redirects"` to get data in `pageData.redirects`.

### Boolean ( "`boolean`")

_Return type: `boolean`_

#### Selector Attribute (`selectorAttribute`)

Get `true | false` if an element matching the selector has a text that satisfies a condition

```typescript
{
  selector: string
  attribute: string
  condition?: (value: string, data: any) => Promise<boolean> | boolean
}
```

- **`selector`**: _Required._ Selector to query the element/s.
- **`attribute`**: _Required._ Attribute from where the text is extracted in the element. Can be an actual attribute of an HTML tag obtained using `element.getAttribute()` or a property such as `textContent`, `outerHTML`, `innerHTML`, `innerText`, `currentSrc`, etc.
- **`condition`**: _Optional. Default: `(value: string)=> value!!`_ Function to apply to text in order to get the resulting boolean.

#### Selector Text Content (`selectorTextContent`)

Same as **Selector Attribute** but with attribute `textContent`

```typescript
{
  selector: string
  condition?: (value: string, data: any) => Promise<boolean> | boolean
}
```

- **`selector`**: _Required._ Selector to query the element/s.
- **`condition`**: _Optional. Default: `(value: string)=> value!!`_ Function to apply to text to get the resulting boolean.

#### Window Object (`windowObject`)

Get a boolean from the object `window` of the Browser

```typescript
{
  path: string
}
```

- **`path`**: _Required._ Path from where the result should be found, from `window`. \_Example: `"product.available"` to get data in `window.product.available`.

#### Custom Data (`customData`)

Get a boolean from `customData`.

```typescript
{
  path: string
}
```

- **`path`**: _Required._ Path from where the result should be found, from `customData`. \_Example: `"products.available"` to get data in `customData.product.available`.

#### Page Data (`pageData`)

Get a boolean from `pageData`.

```typescript
{
  path: string
}
```

- **`path`**: _Required._ Path from where the result should be found, from `pageData`. \_Example: `"redirected"` to get data in `pageData.redirected`.

### Breadcrumbs ( "`breadcrumbs`")

_Return type: `string[]`_

These extractors are specific to get the breadcrumbs of a product

#### List Items (`listItems`)

Get breadcrumbs from `textContent` of `li` elements inside an parent element.
_Internally uses Array Selector Attribute extractor adding `li` to the end of the selector_

```typescript
{
  selector: string
  maxLength?: number
  filter?: string[]
}
```

- **`selector`**: _Required._ Selector of a parent element of the target `li` elements from where the bullets will be extracted.
- **`maxLength`**: _Optional._ Filters the string of the array if they are longer than the indicated amount of characters.
- **`filter`**: _Optional._ Remove elements of the array that matches one of the strings of this array. _Strings of the array are converted to a RegExp (`new RegExp(string)`) to check if they match_

#### Separator (`separator`)

Get text from element's `textContent` and split the result using a RegExp(`separator`).

```typescript
{
  selector: string
  separator?: string
}
```

- **`selector`**: _Required._ Selector of the element to extract it's `textContent`.
- **`separator`**: _Optional. Default: `'\\s.\\s'`_ Regex in string format to split the obtained text.

#### Selector Separator (`selector-separator`)

Gets an element using `selector`, replaces inner elements matching `separator` (another selector) with some specific text and applies logic used in **Separator** strategy to get the resulting breadcrumbs.

```typescript
{
  selector: string
  separator: string
}
```

- **`selector`**: _Required._ Selector of the element to extract it's `textContent`.
- **`separator`**: _Required._ Selector of the element to be removed and replaced by some text to get breadcrumbs.

### Bullets ( "`bullets`")

_Return type: `string[]`_

This extractors are specific to get bullets (an array of strings). Actually, the strategies are the same as the ones present in **Array** extractor type.
_See **Array** extractor types_

### Images ( "`images`")

_Return type: `string[]`_

These extractors are aimed to extract images links using different approaches. Images are hard to obtain. There are some common parameters for every image extractor strategy.

```typescript
{
  baseElementSelector?: string
  imageRegex?: { source: string; flags: string }
  deduplicate?: boolean
  domain?: string
  blacklist?: string[]
  normalize?: boolean
  includeFormatsInRegex?: string[]
  minWidth?: number
  minHeight?: number
}
```

- **`baseElementSelector`**: _Optional. Default: `"body"`._ Every image is looked inside the element matching this selector.
- **`imageRegex`**: _Optional. Default: `{ source: "/(http)?s?:?(\/\/[^"'\s]*\.(?:png|jpg|jpeg|gif)[^"',\s]*)", flags: "gim"}`._ Object that represents the RegExp to filter the images urls after being extracted.
- **`deduplicate`**: _Optional. Default: `true`._ Remove duplicated images from the resulting array.
- **`domain`**: _Optional._ Filter images urls by domain
- **`blacklist`**: _Optional._ Filter images urls matching one of the strings as RegExp.
- **`normalize`**: _Optional. Default: `true`_ Normalizes urls.
- **`includeFormatsInRegex`**: _Optional. Default: `['png', 'jpg', 'jpeg', 'gif']`._ Formats to be included in imageRegex.
- **`minWidth`**: _Optional._ Value in pixels. If specified images are wider in pixels then this value will be filtered from the final result. If `minHeight` is specified too both dimensions should be bigger to not be removed.

#### Html Regex (`htmlRegex`)

Get images from matching images urls using a RegExp in the `outerHTML` of a baseElement.

```typescript
{
  groupBySelector?: string
}
```

- **`groupBySelector`**: _Optional._ If specified the RegExp will run on each element matching the selector but only add to the final result the bigger image obtain inside each element.

#### Carousel (`carousel`)

_Use case example:_
![Carousel Example](https://static.remotasks.com/uploads/flamingo/scrapers/docs/extractors/carousel.gif)

Get images by moving through a carousel either by clicking the "next" arrow or simulating the usage of a keyboard.

_Parameters:_

```typescript
{
  keyCode?: number
  event: 'keypress' | 'click'
  waitMsBetweenEvents?: number
  nextImageSelector: string
  activeImageSelector: string
}
```

- **`event`**: _Required._ Type of event specifies how to move between images. Either buy clicking `nextImageSelector` element or dispatching a Keyboard event on it.
- **`nextImageSelector`**: _Required._ Selector to match the element to be clicked or to dispatch Keyboard event into.
- **`activeImageSelector`**: _Required._ Selector to match element containing active (not hidden) `img` to get the url from its `currentSrc`. It may be something like `"img.active"`
- **`keyCode`**: _Optional. Default: `39`_ Keycode of the key to be simulated as pressed. [_See Keycodes here_](https://docstore.mik.ua/orelly/webprog/DHTML_javascript/0596004672_jvdhtmlckbk-app-b.html)
- **`waitMsBetweenEvents`**: _Optional. Default: `100`_ Time to wait between each click.

#### Img Elements (`carousel`)

Get images by getting urls from an attribute or property of the img elements inside a parent element.

_Parameters:_

```typescript
{
  imgElementsSelector?: string
  filterHidden?: boolean
  imgAttributes?: string[]
}
```

- **`imgElementsSelector`**: _Optional. Default: `"img"`_ Selector of the target img elements.
- **`filterHidden`**: _Optional._ Filters hidden (not visible) img elements from result.
- **`imgAttributes`**: _Optional. Default: `['src']`_ List of attributes of the img elements to get data from. Some useful ones: `src`, `currentSrc`, `data-src`, etc.

#### Thumbnails (`thumbnails`)

_Use case example:_
![Thumbnails Example](https://static.remotasks.com/uploads/flamingo/scrapers/docs/extractors/thumbnails.gif)

Get images by clicking on thumbnails and getting the urls from visible images.

_Parameters:_

```typescript
{
  thumbnailSelector?: string
  thumbnailSectionSelector?: string
  addAllBigImagePerClick?: boolean
  waitMsBetweenClicks?: number
  visibleImageSelector?: string
  visibleImageAttributes?: string[]
}
```

- **`thumbnailSelector`**: _Optional._ Selector of a generic thumbnail to make a click. **It should be a clickable element**. It might be a `<a>` element.
- **`thumbnailSectionSelector`**: _Optional._ Selector of the element containing all the thumbnails, must not contain the main image. Every image inside this section will be clicked to get the urls.
- **`addAllBigImagePerClick`**: _Optional. Default: `false`_ If it's `false` when clicking every thumbnail only the bigger image of the newly visible images is added to the resulting array. If it is `true` all newly visible images are added to the resulting array.
- **`waitMsBetweenEvents`**: _Optional. Default: `100`_ Time to wait between each click.
- **`visibleImageSelector`**: _Optional._ If defined after every click to the thumbnail the `img` element is obtained using this selector. If is not present is deduced by comparing previous visible images and the new ones after the click.
- **`visibleImageAttributes`**: _Optional. Default: `['currentSrc', 'src']`._ List of attributes of the img elements to get data from. Some useful ones: `src`, `currentSrc`, `data-src`, etc.

_ Disclaimer: If `thumbnailSelector` and `thumbnailSectionSelector` the thumbnails where the strategy will click are deduced by looking for every image inside the `baseElementSelector` and detecting the images smaller than the declared `minWidth` and/or `minHeight`._

### Number ( "`number`")

_Return type: `number`_

#### Selector Attribute (`selectorAttribute`)

Get a number from the text of an element's attribute value.

```typescript
{
  selector: string
  attribute: string
  getNumberInText?: (value: string, data: any) => Promise<number> | number
}
```

- **`selector`**: _Required._ Selector to query the element/s.
- **`attribute`**: _Required._ Attribute from where the text is extracted in the element. Can be an actual attribute of an HTML tag obtained using `element.getAttribute()` or a property such as `textContent`, `outerHTML`, `innerHTML`, `innerText`, `currentSrc`, etc.
- **`getNumberInText`**: _Optional. Default: `(value: string)=> Number(value)`_ Function to get number from text obtained in selector.

#### Selector Text Content (`selectorTextContent`)

Same as **Selector Attribute** but with attribute `textContent`

```typescript
{
  selector: string
  getNumberInText?: (value: string, data: any) => Promise<number> | number
}
```

- **`selector`**: _Required._ Selector to query the element.
- **`getNumberInText`**: _Optional. Default: `(value: string)=> Number(value)`_ Function to get number from text obtained in selector.

#### Window Object (`windowObject`)

Get a number from the object `window` of the Browser

```typescript
{
  path: string
}
```

- **`path`**: _Required._ Path from where the result should be found from `window`. _Example: `"product.price"` to get data in `window.product.price`._

#### Custom Data (`customData`)

Get a number from `customData`.

```typescript
{
  path: string
}
```

- **`path`**: _Required._ Path from where the result should be found, from `customData`. _Example: `"products.price"` to get data in `customData.product.price`._

#### Page Data (`pageData`)

Get a number from `pageData`.

```typescript
{
  path: string
}
```

- **`path`**: _Required._ Path from where the result should be found, from `pageData`. _Example: `"redirected"` to get data in `pageData.redirected`._

### Object ( "`object`")

_Return type: `object`_

#### Window Object (`windowObject`)

Get an object from the object `window` of the Browser

```typescript
{
  path: string
}
```

- **`path`**: _Required._ Path from where the result should be found from `window`. _Example: `"product.options"` to get data in `window.product.options`._

#### Custom Data (`customData`)

Get an object from `customData`.

```typescript
{
  path: string
}
```

- **`path`**: _Required._ Path from where the result should be found, from `customData`. _Example: `"products.options"` to get data in `customData.product.options`._

#### Page Data (`pageData`)

Get an object from `pageData`.

```typescript
{
  path: string
}
```

- **`path`**: _Required._ Path from where the result should be found, from `pageData`. _Example: `"data"` to get data in `pageData.data`._

### Options ( "`options`")

_Return type: `{ [key: string]: string }`_

#### Shopify Options (`shopify`)

Get options from `customData` for Shopify scrapers

```typescript
{
  filter?: string[]
  extraOptions?: [string, string][]
}
```

- **`filter`**: Optional.\_ Filters options that include in the key one of the strings of the array.
- **`extraOptions`**: Optional.\_ Add options obtaining data from `customData`, `pageData`, `window` passing a list of tuples where the first element is the key name and the second one the path to get the data. \_For example: `["Size", "customData.product.specialSize"]`.

### Size Chart ( "`sizeChart`")

_Return type: `{ provider: string, data: any }`_

#### Kiwi (`kiwi`)

Obtain size chart for sites using [Kiwi Sizing](https://www.kiwisizing.com/) to manage the Size Charts.
Generates an URL from window.kiwiSize to get a response from KiwiSizing API.
This API provides a JSON whit all the data about size charts and with this data puts together a size chart HTML.

_Does not receive parameters_

### EvaluateFn ( "`evaluateFn`")

_Return type: `any`_

#### Default (`default`)

Run a function and return value

```typescript
{
  fnCode: () => any
}
```

- **`fnCode`**: _Required._ Function to be run

### StaticValue ( "`staticValue`")

_Return type: `any`_

#### Default (`default`)

Returns a value.

```typescript
{
  value: any
}
```

- **`value`**: _Required._ The value to be returned

### Text ( "`text`")

_Return type: `string`_

#### Selector Attribute (`selectorAttribute`)

Get a text from an element's attribute value.

```typescript
{
  selector: string
  unique?: boolean
  joinCharacter?: string
  attribute?: string
}
```

- **`selector`**: _Required._ Selector to query the element/s.
- **`attribute`**: _Required._ Attribute from where the text is extracted in the element. Can be an actual attribute of an HTML tag obtained using `element.getAttribute()` or a property such as `textContent`, `outerHTML`, `innerHTML`, `innerText`, `currentSrc`, etc.
- **`unique`**: _Optional. Default: `true`_ Indicates that the text obtained from the `selector`'s `attribute` should only correspond to the first element that matches the selector (in this case internally uses `document.querySelector`)
- **`joinCharacter`**: _Optional. Default: `" "`_ If `unique=false` resulting text will be the concatenation of the text of the different selectors joined by this character.

#### Selector Text Content (`selectorTextContent`)

Same as **Selector Attribute** but with attribute `textContent`

#### Selector Text Content (`selectorOuterHtml`)

Same as **Selector Attribute** but with attribute `textContent`

#### Window Object (`windowObject`)

Get a string from the object `window` of the Browser

```typescript
{
  path: string
}
```

- **`path`**: _Required._ Path from where the result should be found from `window`. _Example: `"product.price"` to get data in `window.product.price`._

#### Custom Data (`customData`)

Get a string from `customData`.

```typescript
{
  path: string
}
```

- **`path`**: _Required._ Path from where the result should be found, from `customData`. _Example: `"products.price"` to get data in `customData.product.price`._

#### Page Data (`pageData`)

Get a string from `pageData`.

```typescript
{
  path: string
}
```

- **`path`**: _Required._ Path from where the result should be found, from `pageData`. _Example: `"redirected"` to get data in `pageData.redirected`._

### Videos ( "`videos`")

_Return type: `string[]`_

These extractors are aimed to extract video links using different approaches. videos are hard to obtain. There are some common parameters for every video extractor strategy.

```typescript
{
  baseElementSelector?: string
  videoRegex?: { source: string; flags: string }[]
  deduplicate?: boolean
  domain?: string
  blacklist?: string[]
  normalize?: boolean
  includeFormatsInRegex?: string[]
}
```

- **`baseElementSelector`**: _Optional. Default: `"body"`._ Every video is looked inside the element matching this selector.
- **`videoRegex`**: _Optional. Default: `Youtube and Vimeo RegExp`._ Array of objects that represents the RegExp to filter the video urls after being extracted.
- **`deduplicate`**: _Optional. Default: `true`._ Remove duplicated videos from the resulting array.
- **`domain`**: _Optional._ Filter video urls by domain
- **`blacklist`**: _Optional._ Filter videos urls matching one of the strings as RegExp.
- **`normalize`**: _Optional. Default: `true`_ Normalizes urls.
- **`includeFormatsInRegex`**: _Optional. Default: `['png', 'jpg', 'jpeg', 'gif']`._ Formats to be included in imageRegex.

#### Html Regex (`htmlRegex`)

Get videos from matching videos urls using the RegExp in `videoRegex` in the `outerHTML` of a baseElement.

```typescript
{
  groupBySelector?: string
}
```

- **`groupBySelector`**: _Optional._ If specified the RegExp will run on each element matching the selector but only add to the final result the first video obtain inside each element.
