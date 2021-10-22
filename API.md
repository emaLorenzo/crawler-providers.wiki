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

- **`extractorType`**: _Required._ Should be a valid extractor type
- **`validation.mandatory`**: _Optional._ If its `true` the result should exist and depending on the extractors other checks may apply.

- **`extractorParams.strategy`**:_Optional._ Is almost always present, should correspond to a valid strategy of the selected `extractorType`. If it's not necessary is because the `extractorType` only have a `"default"` strategy

- **`extractorParams.postProcess`**: _Optional._ Consists of an array of functions to modify the obtained result by the provider. **The last postProcess function of the array should return the expected return type of the extractor**. The functions receive 2 parameters:
  - `result`: the obtained result of the extractor or the last postProcessFn result
  - `data.input`: Depending on the extractor input the object could contain: `windowObject`, `pageData`, `page`, `customData`.
  - `data.config`: Object that contains the configuration of the extractor.

* **`extractorParams.preProcess`**: _Optional._ Consists of an array of functions to execute before the extractor starts to get data. It receives 2 parameters: `input` and `config` (explained in `extractorParams.postProcess`)

The rest of the attributes inside `extractorParams` are attributes to configure the extractors to work as expected.
In the example: `unique:true` indicates that the text obtained from the `selector`'s `attribute` should only correspond to the first element that matches the selector (in this case internally uses `document.querySelector`)

