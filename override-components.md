# Overriding Component Options at Run Time

## Component Options

View all component options [here](component-options)


## Custom Component Options

Component options may be overridden at runtime via a script tag. The script tag must be included before the bundle tag.

```html
<script>
  window.REZFUSION_COMPONENTS_CONF = {
    // Custom component options
    settings: {
      ...
    },
  };
</script>
<script src="https://aws.path.to.your.bundle.js"></script>
```

The custom options must be namespaced to a `REZFUSION_COMPONENTS_CONF` within `window`.

Example:

```javascript
window.REZFUSION_COMPONENTS_CONF = {
  // Custom component options
  settings: {
    ...
  },
};
```

## Custom Sort Callbacks

Custom sorting functions for search results can be added via the custom component options. One or more custom sort option `object` can be added to the `sortOptions array` - `settings.components.SearchProvider.sortOptions`.

Example:

```javascript
window.REZFUSION_COMPONENTS_CONF = {
  settings: {
    components: {
      SearchProvider: {
        sortOptions: [
          {
            key: 'customSortName',
            label: 'Sort By Rating (ascending)',
            callback: (items, sortOptions) => {
              // Do custom sorting here
              alert('Custom Sort. Reversing Items');
              return items.reverse();
            },
          }
        ],
      }
    }
  }
}
```

### Costom Sort Option Object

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
    return items.reverse();
  }
}
```

### Setting Default Sorting Option

Default sorting option can be set by providing a sorting Optoin `key` to `settings.components.SearchProvider.sort`.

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
