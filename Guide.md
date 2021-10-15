Generate a scraper using a config file and a variants extractor strategy, extend if needed.


## Creating a new scraper

### Create your provider branch

First create a new branch for working on your provider, it has to follow the convention `provider/generalScraper__<provider>`.

For a provider called "jrdunn" you should run:

>>> git checkout -b provider/generalScraper__jrdunn

### Create your config file

Create a typescript file inside `src/providers/generalScraper/scraperConfigs` with the exact same name as your provider.

The file should export an object called `scraperConfig`. In the next steps you will see how to populate the config.

```jsx
import { TScraperConfig } from '../TExtractorConfig'
import { DESCRIPTION_PLACEMENT } from '../../../interfaces/outputProduct'

export const scraperConfig: TScraperConfig = {
	// your config here
}
```