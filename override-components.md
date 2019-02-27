# Overriding Component Options at Run Time

## Component Options

View all component options [here](component-options).


## Custom Component Options

Component options may be overridden at runtime via a script tag. The script tag must be included before the bundle tag.

```html
<script>
  window.REZFUSION_COMPONENTS_CONF = {
    // Custom component options
    settings: {
      ...
    },
    realms: []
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
    elements: {
      // Overriding settings.elements.AvailContainer option
      AvailContainer: 'customappcontainer'
    }
  },
  realms: []
};
```

## Faq and troubleshooting

### My override options are not working.

Make sure your overrides follow the exact shape as found in the [component options documentation](component-options). Make sure that `settings` or `realms` (if you use them) are at the top level of the override object as seen below:

```javascript
// Override options
window.REZFUSION_COMPONENTS_CONF = {
  // Settings key
  settings: {
    elements: {
      AvailContainer: 'app'
    },
    components: {
      ...
    }
  },
  // Realms key
  realms: []
};
```

Additionally check to make sure that your option types patch, what is provided in the documentation - `Strings`, `Array`, `Boolean`, etc.
