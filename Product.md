<big><pre>
  [id](#id): string
  [title](#title): string
  subTitle?: string
  url: string
  metadata: TProductMetadata = {}
  images: string[] = []
  videos: string[] = []
  description?: string
  additionalSections: IDescriptionSection[] = []
  currency?: string
  sku?: string
  brand?: string
  subBrand?: string
  size?: string
  realPrice?: number
  higherPrice?: number
  availability?: boolean
  itemGroupId?: string
  color?: string
  options?: { [key: string]: string }
  gender?: string
  breadcrumbs?: string[]
  ageGroup?: string
  bullets: string[] = []
  keyValuePairs?: { [key: string]: string }
  sizeChartHtml?: string
  sizeChartUrls?: string[]
  sizeChartTitles?: string[]
  sizeChartData?: string[] | { [key: string]: any }
</pre></big>

### id

  Type: `string`. Required. Unique.

  Unique identifier that represents the variant.
  For each variant combination there should be a different id. You can generate and id combining unique attribute values.

  Example: `${itemGroupId}-${variant?.color || ''}-${variant?.size || ''}`

### title

  Type: `string`. Required.

  Title of the product.