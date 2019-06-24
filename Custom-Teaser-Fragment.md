# Returning Custom Fields in Queries

**Warning: this is an advanced settings. Incorrectly overriding this setting could break your search.**

Search result queries can be customized to add modify fields that are returned with our search results. This query can be modified in the admin dashboard, or via [runtime options override](run-time-component-options).

## Creating the Query

All queries are done via graphql. The example query below will return the property id, bedrooms, and bathrooms. Custom teaser fragments can be used to remove un-wanted fields, such as occupancy. Or it can be used to add additional fields to the search results, which can then be used to create a [custom sorting option](custom-sorting), for instance.

### Query

```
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

## Override via runtime options

See the [runtime options override](override-components) section for more detail on how to add runtime configuration override. To add a custom query,
add `teaserFragment` field to the override object inside `settings.components.SearchProvider`:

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
  }
};
```

## Override via admin dashboard

Only authorized users can edit this field. If you do not have permission to edit this field, please contact your administrator.

![Edit Teaser Fragment](images/edit-teaser-fragment.jpg)

To edit the teaser fragment via the admin dashboard, go to a channel, then select edit. Inside the channel edit page, scroll down to Search API Settings. Click + More Settings to show advanced settings form, and scroll down to the teaser fragment field.


