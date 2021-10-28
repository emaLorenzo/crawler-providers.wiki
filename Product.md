<big><pre>
  [id](#id): string
  [title](#title): string
  [subTitle?](#subTitle): string
  [url](#url): string
  [metadata?](#metadata): { [key: string]: any } = {}
  [images](#images): string[] = []
  [videos?](#videos): string[] = []
  [description](#description): string
  [additionalSections](#additionalSections): [IDescriptionSection](#description_section)[] = []
  [currency](#currency)?: string
  [sku?](#sku): string
  [brand?](#brand): string
  [subBrand?](#subBrand): string
  [size?](#size): string
  [realPrice?](#realPrice): number
  [higherPrice?](#higherPrice): number
  [availability?](#availability): boolean
  [itemGroupId?](#itemGroupId): string
  [color?](#color): string
  [options?](#options): { [key: string]: string }
  [gender?](#gender): string
  [breadcrumbs?](#breadcrumbs): string[]
  [ageGroup?](#ageGroup): string
  [bullets](#bullets): string[] = []
  [keyValuePairs?](#keyValuePairs): { [key: string]: string }
  [sizeChartHtml?](#sizeChartHtml): string
  [sizeChartUrls?](#sizeChartUrls): string[]
  [sizeChartTitles?](#sizeChartTitles): string[]
  [sizeChartData?](#sizeChartData): string[] | { [key: string]: any }
</pre></big>

### id

  Type: `string`. Required. Unique.

  Unique identifier that represents the variant.
  For each variant combination there should be a different id. You can generate and id combining unique attribute values.

  Example: `${itemGroupId}-${variant?.color || ''}-${variant?.size || ''}`

### title

  Type: `string`. Required.

  Product title or name of a product. Often the headline of the product page. This will be truncated to less than 65 characters in cases where the website contains a longer title. Do not include subtitles.

### subTitle

  Type: `string`.

  A second title for the product. It's not a paragraph describing the product. Not very common.

### url

  Type: `string`. Required.

  The url of the product being scraped.

  Example: `request.pageUrl`

### metadata
 
  Type: `{
  [key: string]: any
}`.

  Anything additional to the product fields that could be useful. For example, API responses, site metatags or anything related to helping find out what happend in case of an error. This is not client relevant data.

  Example: `mergeMetaTags(await extractMetaTags(page))`

### images

  Type: `string[]`. Required.

  Images url array for the specific product variants without duplicates. If there are different resolutions for the same image it should be added only the bigger one. If the whole product family shares the same images those should be added. Only should be taken in count the images corresponding to a unique variant combination.

  Example: For a product with a red variant, only the images corresponding to the red variant should be added to the red product and so on for each variant.

  ✅ **It's not an error:**
  * If another variant images are added in case selecting another variant **don't change** the images of the product.

  ❌  **It's an error:**
  * If another variant images are added in case selecting another variant **change** the images of the product.
  
### videos

  Type: `string[]`.
  
  Videos url array for the specific product variants without duplicates. It could also be videos related to the product and not specific to the variant. Generic videos not related to the product shouldn't be added. Some videos are accesible after some clicks on a images gallery or pressing buttons.

  Example: Youtube or Vimeo video urls showcasing the product.

### description

  Type: `string`. Required.

  The plain-text that best describes the product. Usually is the closest text to the title. Should match with MAIN DESCRIPTION in description_structured.

  Example: `Long lasting, sheer powder blush provides 10 hours of buildable, natural-looking cheek color for all skin tones.`

  ❌  **It's an error:**
  * Using a text that's not the best describing the product.
  * Taking the description from different blocks of text on the page, it should be only only text paragraph.

### additionalSections
<h4 id="description_placement">DESCRIPTION_PLACEMENT</h4>
<pre>
  MAIN = 'MAIN_DESCRIPTION',
  ADJACENT = 'ADJACENT_DESCRIPTION',
  DISTANT = 'DISTANT_DESCRIPTION',
</pre>

<h4 id="description_section">IDescriptionSection</h4>
<big><pre>
  name: string
  content: string
  description_placement: DESCRIPTION_PLACEMENT
</pre></big>

  Type: `IDescriptionSection[]`. Required.

Most of the sites not only includes one text describing the product but various along the site,  we need to collect them all and not in plain-text but the HTML that wraps each description. The texts should be collected indicating with the `description_placement` property if it's HTML wrapping the main [description](#description), if it's adjacent (close) to the main description or if is distant (needs to scroll through the site or is hidden and needs clicks for it to appear).

  Example: `TODO: put good examples`.

  ❌  **It's an error:**
  * Using a text that's not the best describing the product.
  * Taking the description from different blocks of text on the page, it should be only only text paragraph.

### currency

Type: `string`.

The currency used for the price.

Example: `USD`.

### sku

Type: `string`.

Another id for the variant / family sometimes present visible in the PDP.

❌  **It's an error:**
  * Using a SKU found in the source page but not visible in the PDP.

### brand

Type: `string`.

Brand name or designer of the product.

✅ **It's not an error:**
  * Brand not matching with site's name.
  * Products from the same provider with different brands.

❌  **It's an error:**
  * Using a brands found in the source page but not visible in the PDP.

### subBrand

Type: `string`.

Item brand that represents a different child / sub-brand beneath the family brand.

Example: “JORDAN” from Nike.