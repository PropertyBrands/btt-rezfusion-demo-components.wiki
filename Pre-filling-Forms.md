Component search forms can be pre-filled using query parameters. Each query parameter accepts a JSON encoded string easing the implementation of deeply nested parameters for developers.

Full documentation for all parameters and the types of values they accept can be found by exploring the "Docs" link found in the upper right hand column of the [Rezfusion Blueprint service](https://blueprint.rezfusion.com). Examples of common query use cases are below. All code samples are in modern JavaScript.

## Availability Parameters

`availFilter` is the query parameter used to fill out availability data. Date based components accept only ISO-8601 international standard dates (YYYY-MM-DD) for programmatic inputs. The display format for dates may be localized, but inputs must be ISO-8601 date only format.


```javascript
const availParams = {
  begin: '2019-12-01',
  end: '2019-12-05',
  adult: 1,
  child: 0,
  flex_type: 'D', // stands for days, could also be "W" for weeks
  flex: 3
};

const availParamQueryString = "availFilter=" + JSON.stringify(availParams);
```

## Category Parameters

`categoryFilter` is the query parameter used to fill in category search filters. The values used here would be obtained via the Blueprint service. Category filters support 1 or many filters.

```javascript
const categoryFilters = {
  categories: [
    {
      cat_id: 1,
      operator: "AND", // can also be "OR"
      values: [4,5,6]
    },
    {
      cat_id: 2,
      operator: "OR",
      values: [9, 10]
    }
  ]
};

const categoryFilterQueryString = "categoryFilter=" + JSON.stringify(categoryFilters);
```

## Range Parameters

`bedsFilter`, `bathsFilter`, and `occFilter` all support the same structure for querying by a range. The are all pre-filled individually, but the data structure is the same. Normally, integers are used, but floats will be accepted by any range input.

```javascript
const rangeFilter = {
  min: 1,
  max: 5,
};

// Filtering by Beds
const bedFilterQueryString = "bedsFilter=" + JSON.stringify(rangeFilter);

// Filtering by Baths
const bathFilterQueryString = "bathsFilter=" + JSON.stringify(rangeFilter);

// Filtering by occupancy
const occupancyFilterQueryString = "occFilter=" + JSON.stringify(rangeFilter);
```