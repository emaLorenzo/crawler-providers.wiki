Type: [`checkNotFound`](#checkNotFound) | [`customFunction`](#customFunction) | [`autoScroll`](#autoScroll) [].

Array of functions to be executed right after puppeteer's chromium navigates to the url to be scraped. The most common use case is for checking if the product is not found. 

Each option of the array is composed of a `fnName` and it's `fnParams`.
```
{
  fnName: checkNotFound
  fnParams: Choose of the following templates for your use case.
}
```

## Options

### checkNotFound
  Strategy for checking if the product is not found.
 
  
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

### customFunction
  