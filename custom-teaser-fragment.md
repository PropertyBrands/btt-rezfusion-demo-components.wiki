# Returning Custom Fields in Queries

**Warning: this is an advanced settings. Incorrectly overriding this setting could break your search.**

Search result queries can be customized to add modify fields that are returned with our search results. This query can be modified in the admin dashboard, or via [runtime options override](override-components).

All queries are done via graphql. The example query below will return the property id, bedrooms, and bathrooms. Custom teaser fragments can be used to remove un-wanted fields, such as occupancy. Or it can be used to add additional fields to the search results, which can then be used to create a [custom sorting option](custom-sorting), for instance.

```
results {
  item {
    id,
    beds,
    baths,
  }
}
```

## Override via runtime options

See the [runtime options override](override-components) section for more detail on how to add runtime configuration override. To add a custom query,
add `teaserFragment` field to the override object:

```javascript
window.REZFUSION_COMPONENTS_CONF = {
  settings: {
    components: {
      SearchProvider: {
        teaserFragment: `
          id,
          beds,
          baths,
          occ_total,
          item {
              images(limit: 1) {
                  url,
                  description
              }
              location {
                  latitude,
                  longitude
              }
              id,
              type,
              name,
              remote_id,
              %QUOTE_LIST_FRAGMENT%
          }
        `
      }
    }
  },
  realms: []
};
```

The teaser fragment must contain a `String` representing a graphql query for an `Item`. **All fields must be separated by commas**. See https://blueprint.rezfusion.com/graphql for more information. Click the `Docs` button on the top right of the screen to explore the graphql documentation.

### Tokens

```
{
  ...
  remote_id,
  %QUOTE_LIST_FRAGMENT%
}
```

Be sure to include any required tokens to the query. Below is a list of available tokens.

- `%QUOTE_LIST_FRAGMENT%` - required
