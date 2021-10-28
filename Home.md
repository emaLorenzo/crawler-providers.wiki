Generate a scraper using a config file and a variants extractor strategy, extend if needed.

# Crawler Provider Docs

This guide will walk you through the process of creating a scraper that collects always the same information for the different urls of a webpage and creates a normalized product for each. We call each site to be scraped a **provider**. Each product url could contain different variations of the product, for example it could contain the possibility to change the color or size. We call each of this a **variant** of the product.

_Our end goal is to create a product for each posible variants combination of a provider._

https://www.loom.com/share/64bdbe2a597e4277ac22d6c496d8cb11

Table of contents:

  * [Fundamentals](./Fundamentals)
  * [Guides](./Guides)
    * [Creating a new scraper](./Creating-a-new-scraper)
    * [The scraper config](./The-scraper-config)
    * [Running the scraper](./Running-the-scraper)
    * [Using the Chrome extension](./Chrome-extension)
    * [Debugging](./Debugging)
  * [Examples](./Examples)
  * [Known Issues](#)
    * [Blocking HTTP Headers](#)
    * [The Puppeteer instance don't match local](#)
  * [API Reference](./API)
    * [Product](./Product)
    * [postNavigateFns](./postNavigateFns)
    * [preProcessFn](./preProcessFn)
    * [postProcessFns](./postProcessFns)
    * [variantsExtractor](./variantsExtractor)
    * [propertiesExtractors](./propertiesExtractors)

First time? let's start with [the fundamentals](./Fundamentals).

Wanna take a look at the steps? There is this [guide for you](./Creating-a-new-scraper).

If you are looking for something specific [take a look at the API](./API "API").