# Providing Custom Sort Callbacks

## Custom Sort Callbacks

Custom sorting functions for search results can be added via the custom component options. One or more custom sort option `object` can be added to the `sortOptions array` - `settings.components.SearchProvider.sortOptions`. See [Component Options](component-options) for more info.

Example:

```javascript
window.REZFUSION_COMPONENTS_CONF = {
  settings: {
    components: {
      SearchProvider: {
        sortOptions: [
          // Add one or more custom sorting option
          {
            key: 'customSortName',
            label: 'Sort By Rating (ascending)',
            callback: (items, sortOptions) => {
              // Do custom sorting here
              alert('Custom Sort. Reversing Items');
              // Return the sorted items.
              return items.reverse();
            },
          },
          {
            key: 'anotherCustomSort',
            ...
          }
        ],
      }
    }
  }
}
```

### Custom Sort Option Object

The custom sort option requires three properties, `key`, `label`, and `callback`.

- **key** `String` - A unique identifier for the custom sort option.
- **label** `String` - Human readable name for the sort option. This will be shown in the search result sort dropdown.
- **callback** `Function` - The callback function for the custom sort. Receives `items` and `sortOptions` as arguments. Returns the sorted `items` array.
  - **item** `Array` - The search result items to be sorted.
  - **sortOptions** `Object` - The current sort option.

```javascript
{
  key: 'customSortName',
  label: 'Sort By Rating (ascending)',
  callback: (items, sortOptions) => {
    // Do custom sorting here
    alert('Custom Sort. Reversing Items');
    // Return the sorted items.
    return items.reverse();
  }
}
```

Custom sorting callbacks can be used in conjunction with [custom field queries](custom-teaser-fragment), to sort by additional fields.

### Setting Default Sorting Option

Default sorting option can be set by providing a sorting option `key` to `settings.components.SearchProvider.sort`.

Example:

```javascript
window.REZFUSION_COMPONENTS_CONF = {
  settings: {
    components: {
      SearchProvider: {
        // Provide the key to set as default sorting option.
        sort: 'customSortName',
        sortOptions: [
          {
            // Can use a custom sorting option key if provided.
            key: 'customSortName',
            ...
          }
        ],
      }
    }
  }
}
```
