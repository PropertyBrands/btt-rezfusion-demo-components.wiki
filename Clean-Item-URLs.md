Out of the box, Rezfusion Hub utilizes a query string parameter to look up property information for the details page. While this may be sufficient in some use cases, often times power users want the SEO advantages of having clean URLs. This documentation assumes some understanding of data caching principles, and other programming concepts.

#### Need some help understanding? Check out these links.
- https://moz.com/learn/seo/url
- https://en.wikipedia.org/wiki/Clean_URL

## Implementing Clean URLs.
Rezfusion Hub does not expose configuration to generate URL aliases. It is the responsibility of the Host application to generate a "URL map" that Components can use to look up which path to send which property to. Much like the documentation for providing (Run Time Component Options)[run-time-component-options]. To provide a URL map you must place an object in the DOM for Components to parse. The object itself is very simple and is composed of key/value pairs that map Rezfusion Hub item IDs to paths on the Host application. The implementation *requires* that the `window.REZFUSION_COMPONENTS_ITEM_URL_MAP` key be set *before* inclusion of the script bundle.

```js
window.REZFUSION_COMPONENTS_ITEM_URL_MAP = {
 "XRTAJ1SHAJ==": "/vacation-rentals/my-property-name",
 "XQSAJ1SFAT==": "/vacation-rentals/my-other-property-name",
 ...
}
```

## Generating the URL Map
Users have 2 main options for generating the list of property IDs.
* Manually create the URL map, hardcoding the property IDs and the URL.
* Make an API call to Blueprint to list the IDs and other metadata to automatically create the URL Map.

In either case, we need to ask (Blueprint)[graphql-and-blueprint] what properties are attached to the Channel we are working with, and what their IDs are.

#### Before continuing...
If you haven't explored the page about (Blueprint)[graphql-and-blueprint] OR read the (Glossary of Terms)[glossary-of-terms], we recommend at least skimming those pieces of documentation first.

### GraphQL Queries
The most basic query to receive enough metadata to manually build a URL Map follows:

```
query($channels ChannelFilter!) {
  lodgingProducts(channels: $channels) {
    results {
      item {
        id
        name #Required only to identify the properties themselves
        remote_id #Required only to identify the properties themselves
      }
    }
  }
}
```