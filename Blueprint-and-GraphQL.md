To facilitate searching items and obtaining metadata about items. Rezfusion Hub uses a GraphQL style API called Blueprint. Rezfusion Components interact directly with Blueprint to perform it's own searches. A robust dataset is also available for consumption _outside_ of the Component library.

## Obtaining Metadata and Example Queries

Often times, developers will need to know or store some amount of metadata about items in the Rezfusion Hub ecosystem. 

Take SEO for instance; marketers want to create optimized paths with unique title tags and meta descriptions. For medium to large property management companies, writing descriptions by hand and maintaining them manually is cumbersome and time consuming. If we can cache data in the host application, we can usually make automated choices about how details page paths are treated, or how on page SEO elements are generated. We can also create landing pages with marketing content and property searches.

### Before proceeding...

The following sections of documentation assume a basic understanding of Rezfusion Blueprint, GraphQL query language and JavaScript. If you are unfamiliar with these concepts, please do some research first. Some links:

* [GraphQL Info](https://graphql.org/)
* [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
* Make sure to evaluate the schema documentation provided by Blueprint. You can find it in the top right hand corner of [https://blueprint.rezfusion.com](https://blueprint.rezfusion.com).

## Obtaining basic Item metadata

After creating a Channel and attaching some items. You can visit [https://blueprint.rezfusion.com](https://blueprint.rezfusion.com) to being making queries. 

**NOTE: To use the following queries you must have a valid Channel URL. See your Organization administrator for details.**

#### Retrieve Lodging Products with Category information

First, let's look at the raw query. This query returns a list of lodging products for a particular Channel. We declare exactly the fields we need:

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

#### Example: Make a server to server HTTP request with PHP

Being able to query information in the Blueprint UI is a very useful tool. And can be used when debugging information received from Components. But, what about if we need want to cache some information on an automated basis. We would want a periodic server to server call for that. The code below shows how to execute the call with cURL and PHP.

```php
<?php
  $query = <<<'JSON'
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
JSON;

  $variables = [
    'channels' => [
      'url' => $channel,
    ]
  ];

  $json = json_encode(['query' => $query, 'variables' => $variables]);

  $ch = curl_init();
  curl_setopt($ch, CURLOPT_URL, rezfusion_components_get_blueprint_url());
  curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
  curl_setopt($ch, CURLOPT_CUSTOMREQUEST, 'POST');
  curl_setopt($ch, CURLOPT_POSTFIELDS, $json);
  curl_setopt($ch, CURLOPT_HTTPHEADER, [
      'Content-Type: application/json;charset=utf-8',
    ]
  );

  $response = curl_exec($ch);
  return json_decode($response);
```
