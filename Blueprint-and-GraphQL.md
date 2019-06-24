To facilitate searching items and obtaining metadata about items. Rezfusion Hub uses a GraphQL style API called Blueprint. Rezfusion Components interact directly with Blueprint to perform it's own searches. A robust dataset is also available for consumption _outside_ of the Component library.

## Obtaining Metadata and Example Queries

Often times, developers will need to know or store some amount of metadata about items in the Rezfusion Hub ecosystem. 

Take SEO for instance; marketers want to create optimized paths with unique title tags and meta descriptions. For medium to large property management companies, writing descriptions by hand and maintaining them manually is cumbersome and time consuming. If we can cache data in the host application, we can usually make automated choices about how details page paths are treated, or how on page SEO elements are generated. We can also create landing pages with marketing content and property searches.

### Before proceeding...

The following sections of documentation assume a basic understanding of Rezfusion Blueprint, GraphQL query language and JavaScript. If you are unfamiliar with these concepts, please do some research first. Some links:

* [GraphQL Info](https://graphql.org/)
* [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

## Obtaining basic Item metadata

Query:

```
query($channels:ChannelFilter!) {
  lodgingProducts(channels:$channels) {
    results {
      beds
      baths
      item {
        id
        name
        category_values {
          value {
            name
            id
          }
        }
      }
    }
  }
}
```