### Problem
Running the scraper you see a different page that you would in your browser. 

### Proposed solution
When the scraper is executed it runs a Puppeteer instance with a custom user agent probably different than yours in your browser. You can try setting a different user agent with the following snippet.

```js
await page.setUserAgent(
  'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/94.0.4606.71 Safari/537.36',
)
```