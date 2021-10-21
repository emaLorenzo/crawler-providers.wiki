Type: [`checkNotFound`](#checkNotFound) | [`autoScroll`](#autoScroll) | [`customFunction`](#customFunction) [].

Array of functions to be executed right after puppeteer's chromium navigates to the url to be scraped. The most common use case is for checking if the product is not found. 

Each option of the array is composed of a `fnName` and it's `fnParams`.
```
{
  fnName: checkNotFound
  fnParams: {
    strategy: 'statusCode',
  },
}
```

## Options

### checkNotFound
  Strategy for checking if the product is not found.
 
  **fnParams:**
  ```
  {
    strategy: 'statusCode'
    statusCodes?: number[]
  }
  ```
  ```
  {
    strategy: 'redirected'
  }
  ```
  ```
  {
    strategy: 'windowObject'
    path: string
  }
  ```
  ```
  {
    strategy: 'selectorTextContent'
    selector: string
    matchingText: string
  }
  ```
  ```
  {
    strategy: 'selectorRegex'
    selector: string
    regex: string | RegExp
  }
  ```

### autoScroll
  Executes `autoScroll` helper function.
  No params needed.

### customFunction
  Executes a custom function provided.

  **fnParams:**
  
  ```
  {
    fnCode: (fnParams, page, extractorsDataObj) => {
      // your code here
    }
  }
  ```