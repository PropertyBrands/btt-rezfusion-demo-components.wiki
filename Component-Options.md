The behaviors provided by Rezfusion Components are highly configurable in the administrative UI. However, it is also possible for developers to override these behaviors at run-time of the application.

Instructions for how to interact with options at run-time can be found [here](run-time-component-options).

`v1.1.5 Aug 27, 2019`

<a name="configurationDefault"></a>

 `configurationDefault`
Component Configuration Options

**Kind**: global constant

* [`configurationDefault`](#configurationDefault)
    * [`.settings`](#configurationDefault.settings)
        * [`.elements`](#configurationDefault.settings.elements)
            * [`.AvailContainer`](#configurationDefault.settings.elements.AvailContainer)
            * [`.DetailsPageContainer`](#configurationDefault.settings.elements.DetailsPageContainer)
            * [`.ConfirmationPage`](#configurationDefault.settings.elements.ConfirmationPage)
            * [`.QuickSearch`](#configurationDefault.settings.elements.QuickSearch)
        * ~~[`.showCustomCategories`](#configurationDefault.settings.showCustomCategories)~~
        * [`.folder`](#configurationDefault.settings.folder)
        * [`.guid`](#configurationDefault.settings.guid)
        * [`.dataLayerVariable`](#configurationDefault.settings.dataLayerVariable)
        * [`.components`](#configurationDefault.settings.components)
            * [`.SearchProvider`](#configurationDefault.settings.components.SearchProvider)
                * [`.endpoint`](#configurationDefault.settings.components.SearchProvider.endpoint)
                * [`.channels`](#configurationDefault.settings.components.SearchProvider.channels)
                * [`.itemDetailsPath`](#configurationDefault.settings.components.SearchProvider.itemDetailsPath)
                * [`.sort`](#configurationDefault.settings.components.SearchProvider.sort)
                * [`.sortOptions`](#configurationDefault.settings.components.SearchProvider.sortOptions)
                * [`.teaserFragment`](#configurationDefault.settings.components.SearchProvider.teaserFragment)
                * [`.showExactRangeToggles`](#configurationDefault.settings.components.SearchProvider.showExactRangeToggles)
                * [`.contactNumber`](#configurationDefault.settings.components.SearchProvider.contactNumber)
                * [`.nonBookableResults`](#configurationDefault.settings.components.SearchProvider.nonBookableResults)
                * [`.nonBookableThreshold`](#configurationDefault.settings.components.SearchProvider.nonBookableThreshold)
                * [`.zeroResultMessage`](#configurationDefault.settings.components.SearchProvider.zeroResultMessage)
                * [`.teaserImageSize`](#configurationDefault.settings.components.SearchProvider.teaserImageSize)
                * [`.enableReviews`](#configurationDefault.settings.components.SearchProvider.enableReviews)
            * [`.AvailabilitySearchConsumer`](#configurationDefault.settings.components.AvailabilitySearchConsumer)
                * [`.spsDomain`](#configurationDefault.settings.components.AvailabilitySearchConsumer.spsDomain)
                * [`.confirmationPage`](#configurationDefault.settings.components.AvailabilitySearchConsumer.confirmationPage)
                * [`.options`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
                    * [`.showAdultsChildren`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showAdultsChildren)
                    * [`.showFlex`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showFlex)
                    * [`.maxAdults`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxAdults)
                    * [`.maxChildren`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxChildren)
                    * [`.dateFormat`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.dateFormat)
                    * [`.minStay`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.minStay)
                    * [`.maxStay`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxStay)
                    * [`.increment`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.increment)
                    * [`.turnDays`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.turnDays)
                    * [`.minAdvance`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.minAdvance)
                    * [`.maxAdvance`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxAdvance)
                    * [`.showNightlyPrices`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showNightlyPrices)
                    * [`.showUnavailablePrices`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showUnavailablePrices)
                    * [`.requirePrices`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.requirePrices)
            * [`.QuickSearch`](#configurationDefault.settings.components.QuickSearch)
                * [`.className`](#configurationDefault.settings.components.QuickSearch.className)
                * [`.searchPath`](#configurationDefault.settings.components.QuickSearch.searchPath)
                * [`.maxSizes`](#configurationDefault.settings.components.QuickSearch.maxSizes)
                    * [`.smallMinWidth`](#configurationDefault.settings.components.QuickSearch.maxSizes.smallMinWidth)
                    * [`.largeMinWidth`](#configurationDefault.settings.components.QuickSearch.maxSizes.largeMinWidth)
                * [`.domNode`](#configurationDefault.settings.components.QuickSearch.domNode)
            * [`.Map`](#configurationDefault.settings.components.Map)
                * [`.id`](#configurationDefault.settings.components.Map.id)
                * [`.apiKey`](#configurationDefault.settings.components.Map.apiKey)
                * [`.options`](#configurationDefault.settings.components.Map.options)
                    * [`.center`](#configurationDefault.settings.components.Map.options.center)
                        * [`.lat`](#configurationDefault.settings.components.Map.options.center.lat)
                        * [`.lng`](#configurationDefault.settings.components.Map.options.center.lng)
                    * [`.zoom`](#configurationDefault.settings.components.Map.options.zoom)
                * [`.markerClusterEnable`](#configurationDefault.settings.components.Map.markerClusterEnable)
                * [`.markerClusterOpts`](#configurationDefault.settings.components.Map.markerClusterOpts)
                    * [`.gridSize`](#configurationDefault.settings.components.Map.markerClusterOpts.gridSize)
                    * [`.maxZoom`](#configurationDefault.settings.components.Map.markerClusterOpts.maxZoom)
            * [`.QuoteList`](#configurationDefault.settings.components.QuoteList)
                * [`.buttons`](#configurationDefault.settings.components.QuoteList.buttons)
                    * [`.book`](#configurationDefault.settings.components.QuoteList.buttons.book)
                    * [`.quote`](#configurationDefault.settings.components.QuoteList.buttons.quote)
                * [`.priceDisplayFormat`](#configurationDefault.settings.components.QuoteList.priceDisplayFormat)
            * [`.DetailsPage`](#configurationDefault.settings.components.DetailsPage)
                * [`.options`](#configurationDefault.settings.components.DetailsPage.options)
                    * [`.showLargeAvailabilityCalendar`](#configurationDefault.settings.components.DetailsPage.options.showLargeAvailabilityCalendar)
                    * [`.showRatesTable`](#configurationDefault.settings.components.DetailsPage.options.showRatesTable)
                    * [`.showMap`](#configurationDefault.settings.components.DetailsPage.options.showMap)
                    * [`.showVirtualTour`](#configurationDefault.settings.components.DetailsPage.options.showVirtualTour)
                    * [`.promoteVirtualTour`](#configurationDefault.settings.components.DetailsPage.options.promoteVirtualTour)
                    * [`.showMontageGallery`](#configurationDefault.settings.components.DetailsPage.options.showMontageGallery)
                    * [`.heroImageSize`](#configurationDefault.settings.components.DetailsPage.options.heroImageSize)
                    * [`.fullScreenImageSize`](#configurationDefault.settings.components.DetailsPage.options.fullScreenImageSize)
                    * [`.fullScreenShowThumbnail`](#configurationDefault.settings.components.DetailsPage.options.fullScreenShowThumbnail)
                    * [`.showReviews`](#configurationDefault.settings.components.DetailsPage.options.showReviews)
    * [`.realms`](#configurationDefault.realms)


* * *

<a name="configurationDefault.settings"></a>

# `configurationDefault.settings`
Configuration Settings

**Kind**: static property of [<code>configurationDefault</code>](#configurationDefault)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| settings | <code>Object</code> | Component Settings |


* [`.settings`](#configurationDefault.settings)
    * [`.elements`](#configurationDefault.settings.elements)
        * [`.AvailContainer`](#configurationDefault.settings.elements.AvailContainer)
        * [`.DetailsPageContainer`](#configurationDefault.settings.elements.DetailsPageContainer)
        * [`.ConfirmationPage`](#configurationDefault.settings.elements.ConfirmationPage)
        * [`.QuickSearch`](#configurationDefault.settings.elements.QuickSearch)
    * ~~[`.showCustomCategories`](#configurationDefault.settings.showCustomCategories)~~
    * [`.folder`](#configurationDefault.settings.folder)
    * [`.guid`](#configurationDefault.settings.guid)
    * [`.dataLayerVariable`](#configurationDefault.settings.dataLayerVariable)
    * [`.components`](#configurationDefault.settings.components)
        * [`.SearchProvider`](#configurationDefault.settings.components.SearchProvider)
            * [`.endpoint`](#configurationDefault.settings.components.SearchProvider.endpoint)
            * [`.channels`](#configurationDefault.settings.components.SearchProvider.channels)
            * [`.itemDetailsPath`](#configurationDefault.settings.components.SearchProvider.itemDetailsPath)
            * [`.sort`](#configurationDefault.settings.components.SearchProvider.sort)
            * [`.sortOptions`](#configurationDefault.settings.components.SearchProvider.sortOptions)
            * [`.teaserFragment`](#configurationDefault.settings.components.SearchProvider.teaserFragment)
            * [`.showExactRangeToggles`](#configurationDefault.settings.components.SearchProvider.showExactRangeToggles)
            * [`.contactNumber`](#configurationDefault.settings.components.SearchProvider.contactNumber)
            * [`.nonBookableResults`](#configurationDefault.settings.components.SearchProvider.nonBookableResults)
            * [`.nonBookableThreshold`](#configurationDefault.settings.components.SearchProvider.nonBookableThreshold)
            * [`.zeroResultMessage`](#configurationDefault.settings.components.SearchProvider.zeroResultMessage)
            * [`.teaserImageSize`](#configurationDefault.settings.components.SearchProvider.teaserImageSize)
            * [`.enableReviews`](#configurationDefault.settings.components.SearchProvider.enableReviews)
        * [`.AvailabilitySearchConsumer`](#configurationDefault.settings.components.AvailabilitySearchConsumer)
            * [`.spsDomain`](#configurationDefault.settings.components.AvailabilitySearchConsumer.spsDomain)
            * [`.confirmationPage`](#configurationDefault.settings.components.AvailabilitySearchConsumer.confirmationPage)
            * [`.options`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
                * [`.showAdultsChildren`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showAdultsChildren)
                * [`.showFlex`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showFlex)
                * [`.maxAdults`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxAdults)
                * [`.maxChildren`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxChildren)
                * [`.dateFormat`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.dateFormat)
                * [`.minStay`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.minStay)
                * [`.maxStay`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxStay)
                * [`.increment`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.increment)
                * [`.turnDays`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.turnDays)
                * [`.minAdvance`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.minAdvance)
                * [`.maxAdvance`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxAdvance)
                * [`.showNightlyPrices`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showNightlyPrices)
                * [`.showUnavailablePrices`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showUnavailablePrices)
                * [`.requirePrices`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.requirePrices)
        * [`.QuickSearch`](#configurationDefault.settings.components.QuickSearch)
            * [`.className`](#configurationDefault.settings.components.QuickSearch.className)
            * [`.searchPath`](#configurationDefault.settings.components.QuickSearch.searchPath)
            * [`.maxSizes`](#configurationDefault.settings.components.QuickSearch.maxSizes)
                * [`.smallMinWidth`](#configurationDefault.settings.components.QuickSearch.maxSizes.smallMinWidth)
                * [`.largeMinWidth`](#configurationDefault.settings.components.QuickSearch.maxSizes.largeMinWidth)
            * [`.domNode`](#configurationDefault.settings.components.QuickSearch.domNode)
        * [`.Map`](#configurationDefault.settings.components.Map)
            * [`.id`](#configurationDefault.settings.components.Map.id)
            * [`.apiKey`](#configurationDefault.settings.components.Map.apiKey)
            * [`.options`](#configurationDefault.settings.components.Map.options)
                * [`.center`](#configurationDefault.settings.components.Map.options.center)
                    * [`.lat`](#configurationDefault.settings.components.Map.options.center.lat)
                    * [`.lng`](#configurationDefault.settings.components.Map.options.center.lng)
                * [`.zoom`](#configurationDefault.settings.components.Map.options.zoom)
            * [`.markerClusterEnable`](#configurationDefault.settings.components.Map.markerClusterEnable)
            * [`.markerClusterOpts`](#configurationDefault.settings.components.Map.markerClusterOpts)
                * [`.gridSize`](#configurationDefault.settings.components.Map.markerClusterOpts.gridSize)
                * [`.maxZoom`](#configurationDefault.settings.components.Map.markerClusterOpts.maxZoom)
        * [`.QuoteList`](#configurationDefault.settings.components.QuoteList)
            * [`.buttons`](#configurationDefault.settings.components.QuoteList.buttons)
                * [`.book`](#configurationDefault.settings.components.QuoteList.buttons.book)
                * [`.quote`](#configurationDefault.settings.components.QuoteList.buttons.quote)
            * [`.priceDisplayFormat`](#configurationDefault.settings.components.QuoteList.priceDisplayFormat)
        * [`.DetailsPage`](#configurationDefault.settings.components.DetailsPage)
            * [`.options`](#configurationDefault.settings.components.DetailsPage.options)
                * [`.showLargeAvailabilityCalendar`](#configurationDefault.settings.components.DetailsPage.options.showLargeAvailabilityCalendar)
                * [`.showRatesTable`](#configurationDefault.settings.components.DetailsPage.options.showRatesTable)
                * [`.showMap`](#configurationDefault.settings.components.DetailsPage.options.showMap)
                * [`.showVirtualTour`](#configurationDefault.settings.components.DetailsPage.options.showVirtualTour)
                * [`.promoteVirtualTour`](#configurationDefault.settings.components.DetailsPage.options.promoteVirtualTour)
                * [`.showMontageGallery`](#configurationDefault.settings.components.DetailsPage.options.showMontageGallery)
                * [`.heroImageSize`](#configurationDefault.settings.components.DetailsPage.options.heroImageSize)
                * [`.fullScreenImageSize`](#configurationDefault.settings.components.DetailsPage.options.fullScreenImageSize)
                * [`.fullScreenShowThumbnail`](#configurationDefault.settings.components.DetailsPage.options.fullScreenShowThumbnail)
                * [`.showReviews`](#configurationDefault.settings.components.DetailsPage.options.showReviews)


* * *

<a name="configurationDefault.settings.elements"></a>

## `settings.elements`
Map container components to DOM elements.

**Kind**: static property of [<code>settings</code>](#configurationDefault.settings)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| elements | <code>Object</code> | These represents entry points for the various app elements. |


* [`.elements`](#configurationDefault.settings.elements)
    * [`.AvailContainer`](#configurationDefault.settings.elements.AvailContainer)
    * [`.DetailsPageContainer`](#configurationDefault.settings.elements.DetailsPageContainer)
    * [`.ConfirmationPage`](#configurationDefault.settings.elements.ConfirmationPage)
    * [`.QuickSearch`](#configurationDefault.settings.elements.QuickSearch)


* * *

<a name="configurationDefault.settings.elements.AvailContainer"></a>

### `elements.AvailContainer`
Search Element ID

**Kind**: static property of [<code>elements</code>](#configurationDefault.settings.elements)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| AvailContainer | <code>String</code> | ID of the element to attach the search component. |


* * *

<a name="configurationDefault.settings.elements.DetailsPageContainer"></a>

### `elements.DetailsPageContainer`
Details Page Element ID

**Kind**: static property of [<code>elements</code>](#configurationDefault.settings.elements)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| DetailsPageContainer | <code>String</code> | ID of the element to attach the details page component. |


* * *

<a name="configurationDefault.settings.elements.ConfirmationPage"></a>

### `elements.ConfirmationPage`
Confirmation Page Element ID

**Kind**: static property of [<code>elements</code>](#configurationDefault.settings.elements)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ConfirmationPage | <code>String</code> | ID of the element to attach the confirmation page component. |


* * *

<a name="configurationDefault.settings.elements.QuickSearch"></a>

### `elements.QuickSearch`
Quick Search CSS Selectors

**Kind**: static property of [<code>elements</code>](#configurationDefault.settings.elements)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Comma-delimited | <code>String</code> | list of CSS selectors to mount quick-search components in. |


* * *

<a name="configurationDefault.settings.showCustomCategories"></a>

## ~~`settings.showCustomCategories`~~
***Deprecated***

Show Custom Categories
This option is no longer used and will be removed in the future.

**Kind**: static property of [<code>settings</code>](#configurationDefault.settings)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| showCustomCategories | <code>Boolean</code> | Use custom categories, instead of  categories provided by the property management software. |


* * *

<a name="configurationDefault.settings.folder"></a>

## `settings.folder`
Storage folder name within S3 bucket.

**Kind**: static property of [<code>settings</code>](#configurationDefault.settings)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| folder | <code>String</code> | Auto generated. S3 bucket storage folder. |


* * *

<a name="configurationDefault.settings.guid"></a>

## `settings.guid`
Company GUID.
Entered during creating and editing an organization.
Will automatically get pulled into options.

**Kind**: static property of [<code>settings</code>](#configurationDefault.settings)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| guid | <code>String</code> | Auto generated. Company GUID. |


* * *

<a name="configurationDefault.settings.dataLayerVariable"></a>

## `settings.dataLayerVariable`
Google Tag Manager dataLayer variable
Use the default or use a custom variable name.

**Kind**: static property of [<code>settings</code>](#configurationDefault.settings)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [dataLayerVariable] | <code>String</code> | Tag manager data layer variable name. |


* * *

<a name="configurationDefault.settings.components"></a>

## `settings.components`
Global component options.
These can be overridden via realms.

**Kind**: static property of [<code>settings</code>](#configurationDefault.settings)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| components | <code>Object</code> | Options for various components. |


* [`.components`](#configurationDefault.settings.components)
    * [`.SearchProvider`](#configurationDefault.settings.components.SearchProvider)
        * [`.endpoint`](#configurationDefault.settings.components.SearchProvider.endpoint)
        * [`.channels`](#configurationDefault.settings.components.SearchProvider.channels)
        * [`.itemDetailsPath`](#configurationDefault.settings.components.SearchProvider.itemDetailsPath)
        * [`.sort`](#configurationDefault.settings.components.SearchProvider.sort)
        * [`.sortOptions`](#configurationDefault.settings.components.SearchProvider.sortOptions)
        * [`.teaserFragment`](#configurationDefault.settings.components.SearchProvider.teaserFragment)
        * [`.showExactRangeToggles`](#configurationDefault.settings.components.SearchProvider.showExactRangeToggles)
        * [`.contactNumber`](#configurationDefault.settings.components.SearchProvider.contactNumber)
        * [`.nonBookableResults`](#configurationDefault.settings.components.SearchProvider.nonBookableResults)
        * [`.nonBookableThreshold`](#configurationDefault.settings.components.SearchProvider.nonBookableThreshold)
        * [`.zeroResultMessage`](#configurationDefault.settings.components.SearchProvider.zeroResultMessage)
        * [`.teaserImageSize`](#configurationDefault.settings.components.SearchProvider.teaserImageSize)
        * [`.enableReviews`](#configurationDefault.settings.components.SearchProvider.enableReviews)
    * [`.AvailabilitySearchConsumer`](#configurationDefault.settings.components.AvailabilitySearchConsumer)
        * [`.spsDomain`](#configurationDefault.settings.components.AvailabilitySearchConsumer.spsDomain)
        * [`.confirmationPage`](#configurationDefault.settings.components.AvailabilitySearchConsumer.confirmationPage)
        * [`.options`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
            * [`.showAdultsChildren`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showAdultsChildren)
            * [`.showFlex`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showFlex)
            * [`.maxAdults`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxAdults)
            * [`.maxChildren`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxChildren)
            * [`.dateFormat`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.dateFormat)
            * [`.minStay`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.minStay)
            * [`.maxStay`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxStay)
            * [`.increment`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.increment)
            * [`.turnDays`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.turnDays)
            * [`.minAdvance`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.minAdvance)
            * [`.maxAdvance`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxAdvance)
            * [`.showNightlyPrices`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showNightlyPrices)
            * [`.showUnavailablePrices`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showUnavailablePrices)
            * [`.requirePrices`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.requirePrices)
    * [`.QuickSearch`](#configurationDefault.settings.components.QuickSearch)
        * [`.className`](#configurationDefault.settings.components.QuickSearch.className)
        * [`.searchPath`](#configurationDefault.settings.components.QuickSearch.searchPath)
        * [`.maxSizes`](#configurationDefault.settings.components.QuickSearch.maxSizes)
            * [`.smallMinWidth`](#configurationDefault.settings.components.QuickSearch.maxSizes.smallMinWidth)
            * [`.largeMinWidth`](#configurationDefault.settings.components.QuickSearch.maxSizes.largeMinWidth)
        * [`.domNode`](#configurationDefault.settings.components.QuickSearch.domNode)
    * [`.Map`](#configurationDefault.settings.components.Map)
        * [`.id`](#configurationDefault.settings.components.Map.id)
        * [`.apiKey`](#configurationDefault.settings.components.Map.apiKey)
        * [`.options`](#configurationDefault.settings.components.Map.options)
            * [`.center`](#configurationDefault.settings.components.Map.options.center)
                * [`.lat`](#configurationDefault.settings.components.Map.options.center.lat)
                * [`.lng`](#configurationDefault.settings.components.Map.options.center.lng)
            * [`.zoom`](#configurationDefault.settings.components.Map.options.zoom)
        * [`.markerClusterEnable`](#configurationDefault.settings.components.Map.markerClusterEnable)
        * [`.markerClusterOpts`](#configurationDefault.settings.components.Map.markerClusterOpts)
            * [`.gridSize`](#configurationDefault.settings.components.Map.markerClusterOpts.gridSize)
            * [`.maxZoom`](#configurationDefault.settings.components.Map.markerClusterOpts.maxZoom)
    * [`.QuoteList`](#configurationDefault.settings.components.QuoteList)
        * [`.buttons`](#configurationDefault.settings.components.QuoteList.buttons)
            * [`.book`](#configurationDefault.settings.components.QuoteList.buttons.book)
            * [`.quote`](#configurationDefault.settings.components.QuoteList.buttons.quote)
        * [`.priceDisplayFormat`](#configurationDefault.settings.components.QuoteList.priceDisplayFormat)
    * [`.DetailsPage`](#configurationDefault.settings.components.DetailsPage)
        * [`.options`](#configurationDefault.settings.components.DetailsPage.options)
            * [`.showLargeAvailabilityCalendar`](#configurationDefault.settings.components.DetailsPage.options.showLargeAvailabilityCalendar)
            * [`.showRatesTable`](#configurationDefault.settings.components.DetailsPage.options.showRatesTable)
            * [`.showMap`](#configurationDefault.settings.components.DetailsPage.options.showMap)
            * [`.showVirtualTour`](#configurationDefault.settings.components.DetailsPage.options.showVirtualTour)
            * [`.promoteVirtualTour`](#configurationDefault.settings.components.DetailsPage.options.promoteVirtualTour)
            * [`.showMontageGallery`](#configurationDefault.settings.components.DetailsPage.options.showMontageGallery)
            * [`.heroImageSize`](#configurationDefault.settings.components.DetailsPage.options.heroImageSize)
            * [`.fullScreenImageSize`](#configurationDefault.settings.components.DetailsPage.options.fullScreenImageSize)
            * [`.fullScreenShowThumbnail`](#configurationDefault.settings.components.DetailsPage.options.fullScreenShowThumbnail)
            * [`.showReviews`](#configurationDefault.settings.components.DetailsPage.options.showReviews)


* * *

<a name="configurationDefault.settings.components.SearchProvider"></a>

### `components.SearchProvider`
Search API option

**Kind**: static property of [<code>components</code>](#configurationDefault.settings.components)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| SearchProvider | <code>Object</code> | SearchProvider component options. |


* [`.SearchProvider`](#configurationDefault.settings.components.SearchProvider)
    * [`.endpoint`](#configurationDefault.settings.components.SearchProvider.endpoint)
    * [`.channels`](#configurationDefault.settings.components.SearchProvider.channels)
    * [`.itemDetailsPath`](#configurationDefault.settings.components.SearchProvider.itemDetailsPath)
    * [`.sort`](#configurationDefault.settings.components.SearchProvider.sort)
    * [`.sortOptions`](#configurationDefault.settings.components.SearchProvider.sortOptions)
    * [`.teaserFragment`](#configurationDefault.settings.components.SearchProvider.teaserFragment)
    * [`.showExactRangeToggles`](#configurationDefault.settings.components.SearchProvider.showExactRangeToggles)
    * [`.contactNumber`](#configurationDefault.settings.components.SearchProvider.contactNumber)
    * [`.nonBookableResults`](#configurationDefault.settings.components.SearchProvider.nonBookableResults)
    * [`.nonBookableThreshold`](#configurationDefault.settings.components.SearchProvider.nonBookableThreshold)
    * [`.zeroResultMessage`](#configurationDefault.settings.components.SearchProvider.zeroResultMessage)
    * [`.teaserImageSize`](#configurationDefault.settings.components.SearchProvider.teaserImageSize)
    * [`.enableReviews`](#configurationDefault.settings.components.SearchProvider.enableReviews)


* * *

<a name="configurationDefault.settings.components.SearchProvider.endpoint"></a>

#### `SearchProvider.endpoint`
Search API Endpoint
Modifying this could break the rental search.

**Kind**: static property of [<code>SearchProvider</code>](#configurationDefault.settings.components.SearchProvider)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| endpoint | <code>String</code> | Endpoint for the graphql service. |


* * *

<a name="configurationDefault.settings.components.SearchProvider.channels"></a>

#### `SearchProvider.channels`
Channel URL
Used to search a specific channel. This is auto generated,
but can be overridden at runtime.

**Kind**: static property of [<code>SearchProvider</code>](#configurationDefault.settings.components.SearchProvider)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| channel | <code>String</code> | URL for the channel to search. |


* * *

<a name="configurationDefault.settings.components.SearchProvider.itemDetailsPath"></a>

#### `SearchProvider.itemDetailsPath`
Item details URL
Enter url for the items details page.

**Kind**: static property of [<code>SearchProvider</code>](#configurationDefault.settings.components.SearchProvider)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| itemDetailsPath | <code>String</code> | Path to the details page. |


* * *

<a name="configurationDefault.settings.components.SearchProvider.sort"></a>

#### `SearchProvider.sort`
Default Result Sorting

Default sorting for search result

**Kind**: static property of [<code>SearchProvider</code>](#configurationDefault.settings.components.SearchProvider)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [sort] | <code>String</code> | Default sorting option. |


* * *

<a name="configurationDefault.settings.components.SearchProvider.sortOptions"></a>

#### `SearchProvider.sortOptions`
Custom Sorting Algorithm.
Add custom sorting to search results using runtime overrides.

**Kind**: static property of [<code>SearchProvider</code>](#configurationDefault.settings.components.SearchProvider)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [sortOptions] | <code>Array</code> | Provide custom sorting options. |

**Example**
```js
[
 {
   key: "customSortOption",
   label: "Sort By Ratings",
   callback: (items, sortOptions) => {
     return items.reverse();
   }
 }
]
```

* * *

<a name="configurationDefault.settings.components.SearchProvider.teaserFragment"></a>

#### `SearchProvider.teaserFragment`
Teaser Fragment Override
Create Custom graphql queries for teasers. Teaser fragment include fields
to search results such as beds, bathrooms, occupancy. Override to add custom fields,
or remove existing ones from the query.

**Kind**: static property of [<code>SearchProvider</code>](#configurationDefault.settings.components.SearchProvider)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [teaserFragment] | <code>String</code> | Graphql query fragment for search teasers. |


* * *

<a name="configurationDefault.settings.components.SearchProvider.showExactRangeToggles"></a>

#### `SearchProvider.showExactRangeToggles`
Use Exact Values for Range Filters
Select whether bedroom, bathroom, occupancy filters
will allow guests to search by the exact match.

If not set, search filters will search by the minimum value.

**Kind**: static property of [<code>SearchProvider</code>](#configurationDefault.settings.components.SearchProvider)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [showExactRangeToggles] | <code>Boolean</code> | Toggle whether to search my minimum or exact value. |


* * *

<a name="configurationDefault.settings.components.SearchProvider.contactNumber"></a>

#### `SearchProvider.contactNumber`
Contact Number

A telephone number for customers to call to inquire about bookings.
Leave unset to not display a number.

**Kind**: static property of [<code>SearchProvider</code>](#configurationDefault.settings.components.SearchProvider)
**Properties**

| Name | Type |
| --- | --- |
| [contactNumber] | <code>String</code> |


* * *

<a name="configurationDefault.settings.components.SearchProvider.nonBookableResults"></a>

#### `SearchProvider.nonBookableResults`
Minimum Stay Rule Results

By enabling this option, when each guests search for N nights stay,
you can show any units with minimum of N+ nights or even monthly units.

**Kind**: static property of [<code>SearchProvider</code>](#configurationDefault.settings.components.SearchProvider)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [nonBookableResults] | <code>Boolean</code> | Show units with availability, but do not meet availability restrictions. |


* * *

<a name="configurationDefault.settings.components.SearchProvider.nonBookableThreshold"></a>

#### `SearchProvider.nonBookableThreshold`
Minimum Stay Rule Threshold

If it is an integer, non-bookable results will be automatically included
in search results if the total number of bookable results is equal to or less than the threshold.
Set to 0 to only include non-bookable results when no bookable results are
available.
Set to -1 to disable.

**Kind**: static property of [<code>SearchProvider</code>](#configurationDefault.settings.components.SearchProvider)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [nonBookableThreshold] | <code>Number</code> | Maximum number of results to display non bookable results. |


* * *

<a name="configurationDefault.settings.components.SearchProvider.zeroResultMessage"></a>

#### `SearchProvider.zeroResultMessage`
Zero Result Message

Message to show users when search returns zero available properties.

**Kind**: static property of [<code>SearchProvider</code>](#configurationDefault.settings.components.SearchProvider)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [zeroResultMessage] | <code>String</code> | Message to show users when zero properties are available. |


* * *

<a name="configurationDefault.settings.components.SearchProvider.teaserImageSize"></a>

#### `SearchProvider.teaserImageSize`
Teaser Image Size

Set the image size for the teaser image.

**Kind**: static property of [<code>SearchProvider</code>](#configurationDefault.settings.components.SearchProvider)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [teaserImageSize] | <code>Number</code> | Size for the teaser image. Values can be -1, 0, 1, 2, 3, 4. Set to -1 to use default. |


* * *

<a name="configurationDefault.settings.components.SearchProvider.enableReviews"></a>

#### `SearchProvider.enableReviews`
Enable Reviews

Enable review functionality for the channel.

**Kind**: static property of [<code>SearchProvider</code>](#configurationDefault.settings.components.SearchProvider)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [enableReviews] | <code>Boolean</code> | Enables or disables reviews for the channel. |


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer"></a>

### `components.AvailabilitySearchConsumer`
Availability Search API Settings

**Kind**: static property of [<code>components</code>](#configurationDefault.settings.components)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| AvailabilitySearchConsumer | <code>Object</code> | Availability search component options. |


* [`.AvailabilitySearchConsumer`](#configurationDefault.settings.components.AvailabilitySearchConsumer)
    * [`.spsDomain`](#configurationDefault.settings.components.AvailabilitySearchConsumer.spsDomain)
    * [`.confirmationPage`](#configurationDefault.settings.components.AvailabilitySearchConsumer.confirmationPage)
    * [`.options`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
        * [`.showAdultsChildren`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showAdultsChildren)
        * [`.showFlex`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showFlex)
        * [`.maxAdults`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxAdults)
        * [`.maxChildren`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxChildren)
        * [`.dateFormat`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.dateFormat)
        * [`.minStay`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.minStay)
        * [`.maxStay`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxStay)
        * [`.increment`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.increment)
        * [`.turnDays`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.turnDays)
        * [`.minAdvance`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.minAdvance)
        * [`.maxAdvance`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxAdvance)
        * [`.showNightlyPrices`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showNightlyPrices)
        * [`.showUnavailablePrices`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showUnavailablePrices)
        * [`.requirePrices`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.requirePrices)


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.spsDomain"></a>

#### `AvailabilitySearchConsumer.spsDomain`
Secure Payment Server Domain

Enter the URL for the secure payment server.

**Kind**: static property of [<code>AvailabilitySearchConsumer</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| spsDomain | <code>String</code> | Path to the secure payment service. |


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.confirmationPage"></a>

#### `AvailabilitySearchConsumer.confirmationPage`
Booking Confirmation Page URL.
Enter the full path to the confirmation page.

**Kind**: static property of [<code>AvailabilitySearchConsumer</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| confirmationPage | <code>String</code> | Full url to the confirmation page. |


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.options"></a>

#### `AvailabilitySearchConsumer.options`
Options for availability search components.

**Kind**: static property of [<code>AvailabilitySearchConsumer</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | Options to tweak availability search. |


* [`.options`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
    * [`.showAdultsChildren`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showAdultsChildren)
    * [`.showFlex`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showFlex)
    * [`.maxAdults`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxAdults)
    * [`.maxChildren`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxChildren)
    * [`.dateFormat`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.dateFormat)
    * [`.minStay`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.minStay)
    * [`.maxStay`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxStay)
    * [`.increment`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.increment)
    * [`.turnDays`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.turnDays)
    * [`.minAdvance`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.minAdvance)
    * [`.maxAdvance`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxAdvance)
    * [`.showNightlyPrices`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showNightlyPrices)
    * [`.showUnavailablePrices`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.showUnavailablePrices)
    * [`.requirePrices`](#configurationDefault.settings.components.AvailabilitySearchConsumer.options.requirePrices)


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.options.showAdultsChildren"></a>

##### `options.showAdultsChildren`
Show Adults and Children

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [showAdultsChildren] | <code>Boolean</code> | Show the adults and children field with the date search. |


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.options.showFlex"></a>

##### `options.showFlex`
Show flexible Search Option

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [showFlex] | <code>Boolean</code> | Show flexible search field. |


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxAdults"></a>

##### `options.maxAdults`
Set the maximum allowable adults.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [maxAdults] | <code>Number</code> | Maximum adults allowed. |


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxChildren"></a>

##### `options.maxChildren`
Set the maximum allowable children.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [maxChildren] | <code>Number</code> | Maximum children allowed. |


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.options.dateFormat"></a>

##### `options.dateFormat`
Date Format
Override how dates are displayed in date entry fields and popup datepickers.
Must be a valid ISO format.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [dateFormat] | <code>String</code> | Availability calendar date format. |


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.options.minStay"></a>

##### `options.minStay`
Minimum Stay
Enter a number from 1 to 30. Specify the minimum stay length.
This will restrict the users to selecting date ranges
of at least the specified number of days in availability searches.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [minStay] | <code>Number</code> | Minimum stay restriction. |


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxStay"></a>

##### `options.maxStay`
Maximum Stay
Enter a number from 1 to 730. Specify the maximum advanced booking.
This will restrict the users to selecting departure
dates at most the specified number of days advance.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [maxStay] | <code>Number</code> | Maximum stay restriction. |


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.options.increment"></a>

##### `options.increment`
Next available set of end point.
Ex. required 7 nights stay.
Set length of stay.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [increment] | <code>Number</code> | Set length of stay. |


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.options.turnDays"></a>

##### `options.turnDays`
Turn Days
Choose which days to allow check-ins

1 - Sunday
2 - Monday
...
7 - Saturday

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [turnDays] | <code>Array</code> | Days to allow check-ins. |


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.options.minAdvance"></a>

##### `options.minAdvance`
Minimum Advanced Booking
Enter a number from 0 to 30. Specify the minimum advanced booking.
This will restrict the users to selecting arrival dates
at least the specified number of days advance.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [minAdvance] | <code>Number</code> | Minimum advance stay restriction. |


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.options.maxAdvance"></a>

##### `options.maxAdvance`
Maximum Advanced Booking
Enter a number from 1 to 730. Specify the maximum advanced booking.
This will restrict the users to selecting departure dates
at most the specified number of days advance.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [maxAdvance] | <code>Number</code> | Maximum advance stay restriction. |


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.options.showNightlyPrices"></a>

##### `options.showNightlyPrices`
Show Nightly Prices

Shows nightly prices in availability calendar.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [showNightlyPrices] | <code>Boolean</code> | Shows nightly rates in calendar. |


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.options.showUnavailablePrices"></a>

##### `options.showUnavailablePrices`
Show Prices for Unavailable Dates

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [showUnavailablePrices] | <code>Boolean</code> | Shows rates in unavailable dates. |


* * *

<a name="configurationDefault.settings.components.AvailabilitySearchConsumer.options.requirePrices"></a>

##### `options.requirePrices`
Required Prices

Dates without prices will be considered unavailable regardless of availability status.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.AvailabilitySearchConsumer.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [requirePrices] | <code>Boolean</code> | Only allow dates with prices to be available. |


* * *

<a name="configurationDefault.settings.components.QuickSearch"></a>

### `components.QuickSearch`
QuickSearch component options

**Kind**: static property of [<code>components</code>](#configurationDefault.settings.components)
**Properties**

| Name | Type |
| --- | --- |
| Options | <code>Object</code> |


* [`.QuickSearch`](#configurationDefault.settings.components.QuickSearch)
    * [`.className`](#configurationDefault.settings.components.QuickSearch.className)
    * [`.searchPath`](#configurationDefault.settings.components.QuickSearch.searchPath)
    * [`.maxSizes`](#configurationDefault.settings.components.QuickSearch.maxSizes)
        * [`.smallMinWidth`](#configurationDefault.settings.components.QuickSearch.maxSizes.smallMinWidth)
        * [`.largeMinWidth`](#configurationDefault.settings.components.QuickSearch.maxSizes.largeMinWidth)
    * [`.domNode`](#configurationDefault.settings.components.QuickSearch.domNode)


* * *

<a name="configurationDefault.settings.components.QuickSearch.className"></a>

#### `QuickSearch.className`
CSS Class name to add to the element.

**Kind**: static property of [<code>QuickSearch</code>](#configurationDefault.settings.components.QuickSearch)
**Properties**

| Type |
| --- |
| <code>String</code> |


* * *

<a name="configurationDefault.settings.components.QuickSearch.searchPath"></a>

#### `QuickSearch.searchPath`
Search path to point to

**Kind**: static property of [<code>QuickSearch</code>](#configurationDefault.settings.components.QuickSearch)
**Properties**

| Type |
| --- |
| <code>String</code> |


* * *

<a name="configurationDefault.settings.components.QuickSearch.maxSizes"></a>

#### `QuickSearch.maxSizes`
Breakpoint sizes

**Kind**: static property of [<code>QuickSearch</code>](#configurationDefault.settings.components.QuickSearch)
**Properties**

| Type |
| --- |
| <code>Object</code> |


* [`.maxSizes`](#configurationDefault.settings.components.QuickSearch.maxSizes)
    * [`.smallMinWidth`](#configurationDefault.settings.components.QuickSearch.maxSizes.smallMinWidth)
    * [`.largeMinWidth`](#configurationDefault.settings.components.QuickSearch.maxSizes.largeMinWidth)


* * *

<a name="configurationDefault.settings.components.QuickSearch.maxSizes.smallMinWidth"></a>

##### `maxSizes.smallMinWidth`
Small breakpoint

**Kind**: static property of [<code>maxSizes</code>](#configurationDefault.settings.components.QuickSearch.maxSizes)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [smallMinWidth] | <code>Number</code> | Pixel width to add the small class. |


* * *

<a name="configurationDefault.settings.components.QuickSearch.maxSizes.largeMinWidth"></a>

##### `maxSizes.largeMinWidth`
Small breakpoint

**Kind**: static property of [<code>maxSizes</code>](#configurationDefault.settings.components.QuickSearch.maxSizes)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [largeMinWidth] | <code>Number</code> | Pixel width to add the large class. |


* * *

<a name="configurationDefault.settings.components.QuickSearch.domNode"></a>

#### `QuickSearch.domNode`
HTML Element wrapping the element.

**Kind**: static property of [<code>QuickSearch</code>](#configurationDefault.settings.components.QuickSearch)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [domNode] | <code>HTMLElement</code> | Used to determine the breakpoint classes. |


* * *

<a name="configurationDefault.settings.components.Map"></a>

### `components.Map`
Map component options

**Kind**: static property of [<code>components</code>](#configurationDefault.settings.components)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Map | <code>Object</code> | Search map options. |


* [`.Map`](#configurationDefault.settings.components.Map)
    * [`.id`](#configurationDefault.settings.components.Map.id)
    * [`.apiKey`](#configurationDefault.settings.components.Map.apiKey)
    * [`.options`](#configurationDefault.settings.components.Map.options)
        * [`.center`](#configurationDefault.settings.components.Map.options.center)
            * [`.lat`](#configurationDefault.settings.components.Map.options.center.lat)
            * [`.lng`](#configurationDefault.settings.components.Map.options.center.lng)
        * [`.zoom`](#configurationDefault.settings.components.Map.options.zoom)
    * [`.markerClusterEnable`](#configurationDefault.settings.components.Map.markerClusterEnable)
    * [`.markerClusterOpts`](#configurationDefault.settings.components.Map.markerClusterOpts)
        * [`.gridSize`](#configurationDefault.settings.components.Map.markerClusterOpts.gridSize)
        * [`.maxZoom`](#configurationDefault.settings.components.Map.markerClusterOpts.maxZoom)


* * *

<a name="configurationDefault.settings.components.Map.id"></a>

#### `Map.id`
Map element ID
Enter ID to attach to the map element.

**Kind**: static property of [<code>Map</code>](#configurationDefault.settings.components.Map)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| id | <code>String</code> | Element ID to attach map to. |


* * *

<a name="configurationDefault.settings.components.Map.apiKey"></a>

#### `Map.apiKey`
Google Maps api key

**Kind**: static property of [<code>Map</code>](#configurationDefault.settings.components.Map)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| apiKey | <code>String</code> | Google maps API key. |


* * *

<a name="configurationDefault.settings.components.Map.options"></a>

#### `Map.options`
Map configuration

**Kind**: static property of [<code>Map</code>](#configurationDefault.settings.components.Map)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | Map api settings. |


* [`.options`](#configurationDefault.settings.components.Map.options)
    * [`.center`](#configurationDefault.settings.components.Map.options.center)
        * [`.lat`](#configurationDefault.settings.components.Map.options.center.lat)
        * [`.lng`](#configurationDefault.settings.components.Map.options.center.lng)
    * [`.zoom`](#configurationDefault.settings.components.Map.options.zoom)


* * *

<a name="configurationDefault.settings.components.Map.options.center"></a>

##### `options.center`
Default location to center the map.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.Map.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [center] | <code>Object</code> | Default location to center the map. |


* [`.center`](#configurationDefault.settings.components.Map.options.center)
    * [`.lat`](#configurationDefault.settings.components.Map.options.center.lat)
    * [`.lng`](#configurationDefault.settings.components.Map.options.center.lng)


* * *

<a name="configurationDefault.settings.components.Map.options.center.lat"></a>

###### `center.lat`
Latitude for center location

**Kind**: static property of [<code>center</code>](#configurationDefault.settings.components.Map.options.center)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| lat | <code>Number</code> | Latitude for center point. |


* * *

<a name="configurationDefault.settings.components.Map.options.center.lng"></a>

###### `center.lng`
Longitude for center location

**Kind**: static property of [<code>center</code>](#configurationDefault.settings.components.Map.options.center)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| lng | <code>Number</code> | Longitude for center point. |


* * *

<a name="configurationDefault.settings.components.Map.options.zoom"></a>

##### `options.zoom`
Default map zoom
The initial resolution at which to display the map is set by the zoom property,
where zoom 0 corresponds to a map of the Earth fully zoomed out,
and larger zoom levels zoom in at a higher resolution.
Specify zoom level as an integer.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.Map.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| zoom | <code>Number</code> | Default map zoom. |


* * *

<a name="configurationDefault.settings.components.Map.markerClusterEnable"></a>

#### `Map.markerClusterEnable`
Enable Marker Clustering

Group together map markers that are close to each other.

**Kind**: static property of [<code>Map</code>](#configurationDefault.settings.components.Map)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [markerClusterEnable] | <code>Boolean</code> | Group map markers that are close together. |


* * *

<a name="configurationDefault.settings.components.Map.markerClusterOpts"></a>

#### `Map.markerClusterOpts`
Options for marker cluster

**Kind**: static property of [<code>Map</code>](#configurationDefault.settings.components.Map)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [markerClusterOpts] | <code>Object</code> | Options for marker clustering. |


* [`.markerClusterOpts`](#configurationDefault.settings.components.Map.markerClusterOpts)
    * [`.gridSize`](#configurationDefault.settings.components.Map.markerClusterOpts.gridSize)
    * [`.maxZoom`](#configurationDefault.settings.components.Map.markerClusterOpts.maxZoom)


* * *

<a name="configurationDefault.settings.components.Map.markerClusterOpts.gridSize"></a>

##### `markerClusterOpts.gridSize`
Cluster Grid Size

The grid size of a cluster in pixels. The grid is a square.
Markers within the grid will be grouped together.

**Kind**: static property of [<code>markerClusterOpts</code>](#configurationDefault.settings.components.Map.markerClusterOpts)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [gridSize] | <code>Number</code> | Area which to group together markers. |


* * *

<a name="configurationDefault.settings.components.Map.markerClusterOpts.maxZoom"></a>

##### `markerClusterOpts.maxZoom`
Max Zoom Level for Clustering

The maximum zoom level at which clustering is enabled.

**Kind**: static property of [<code>markerClusterOpts</code>](#configurationDefault.settings.components.Map.markerClusterOpts)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [maxZoom] | <code>Number</code> | Max zoom level to allow clustering. |


* * *

<a name="configurationDefault.settings.components.QuoteList"></a>

### `components.QuoteList`
QuoteList component options

**Kind**: static property of [<code>components</code>](#configurationDefault.settings.components)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| QuoteList | <code>Object</code> | Quote API options. |


* [`.QuoteList`](#configurationDefault.settings.components.QuoteList)
    * [`.buttons`](#configurationDefault.settings.components.QuoteList.buttons)
        * [`.book`](#configurationDefault.settings.components.QuoteList.buttons.book)
        * [`.quote`](#configurationDefault.settings.components.QuoteList.buttons.quote)
    * [`.priceDisplayFormat`](#configurationDefault.settings.components.QuoteList.priceDisplayFormat)


* * *

<a name="configurationDefault.settings.components.QuoteList.buttons"></a>

#### `QuoteList.buttons`
Set labels for book now and detailed quote buttons

**Kind**: static property of [<code>QuoteList</code>](#configurationDefault.settings.components.QuoteList)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| button | <code>Object</code> | Quote button options. |


* [`.buttons`](#configurationDefault.settings.components.QuoteList.buttons)
    * [`.book`](#configurationDefault.settings.components.QuoteList.buttons.book)
    * [`.quote`](#configurationDefault.settings.components.QuoteList.buttons.quote)


* * *

<a name="configurationDefault.settings.components.QuoteList.buttons.book"></a>

##### `buttons.book`
Book now button label

**Kind**: static property of [<code>buttons</code>](#configurationDefault.settings.components.QuoteList.buttons)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| book | <code>String</code> | Book now button label. |


* * *

<a name="configurationDefault.settings.components.QuoteList.buttons.quote"></a>

##### `buttons.quote`
Details quote button lable

**Kind**: static property of [<code>buttons</code>](#configurationDefault.settings.components.QuoteList.buttons)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| quote | <code>String</code> | Detailed quote button label. |


* * *

<a name="configurationDefault.settings.components.QuoteList.priceDisplayFormat"></a>

#### `QuoteList.priceDisplayFormat`
Price Display Format

Choose an option to break the total price down by travelers, nights, etc..

**Kind**: static property of [<code>QuoteList</code>](#configurationDefault.settings.components.QuoteList)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| priceDisplayFormat | <code>Number</code> | The type of the price display format. |

**Example**
```js
'Price Per Night': 8,
'Price Per Week': 16,
'Price Per Person': 64,
'Price Per Stay': 128,
```

* * *

<a name="configurationDefault.settings.components.DetailsPage"></a>

### `components.DetailsPage`
Details Page component options

**Kind**: static property of [<code>components</code>](#configurationDefault.settings.components)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| DetailsPage | <code>Object</code> | Details page settings. |


* [`.DetailsPage`](#configurationDefault.settings.components.DetailsPage)
    * [`.options`](#configurationDefault.settings.components.DetailsPage.options)
        * [`.showLargeAvailabilityCalendar`](#configurationDefault.settings.components.DetailsPage.options.showLargeAvailabilityCalendar)
        * [`.showRatesTable`](#configurationDefault.settings.components.DetailsPage.options.showRatesTable)
        * [`.showMap`](#configurationDefault.settings.components.DetailsPage.options.showMap)
        * [`.showVirtualTour`](#configurationDefault.settings.components.DetailsPage.options.showVirtualTour)
        * [`.promoteVirtualTour`](#configurationDefault.settings.components.DetailsPage.options.promoteVirtualTour)
        * [`.showMontageGallery`](#configurationDefault.settings.components.DetailsPage.options.showMontageGallery)
        * [`.heroImageSize`](#configurationDefault.settings.components.DetailsPage.options.heroImageSize)
        * [`.fullScreenImageSize`](#configurationDefault.settings.components.DetailsPage.options.fullScreenImageSize)
        * [`.fullScreenShowThumbnail`](#configurationDefault.settings.components.DetailsPage.options.fullScreenShowThumbnail)
        * [`.showReviews`](#configurationDefault.settings.components.DetailsPage.options.showReviews)


* * *

<a name="configurationDefault.settings.components.DetailsPage.options"></a>

#### `DetailsPage.options`
Details page options

**Kind**: static property of [<code>DetailsPage</code>](#configurationDefault.settings.components.DetailsPage)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | Options for the details page component. |


* [`.options`](#configurationDefault.settings.components.DetailsPage.options)
    * [`.showLargeAvailabilityCalendar`](#configurationDefault.settings.components.DetailsPage.options.showLargeAvailabilityCalendar)
    * [`.showRatesTable`](#configurationDefault.settings.components.DetailsPage.options.showRatesTable)
    * [`.showMap`](#configurationDefault.settings.components.DetailsPage.options.showMap)
    * [`.showVirtualTour`](#configurationDefault.settings.components.DetailsPage.options.showVirtualTour)
    * [`.promoteVirtualTour`](#configurationDefault.settings.components.DetailsPage.options.promoteVirtualTour)
    * [`.showMontageGallery`](#configurationDefault.settings.components.DetailsPage.options.showMontageGallery)
    * [`.heroImageSize`](#configurationDefault.settings.components.DetailsPage.options.heroImageSize)
    * [`.fullScreenImageSize`](#configurationDefault.settings.components.DetailsPage.options.fullScreenImageSize)
    * [`.fullScreenShowThumbnail`](#configurationDefault.settings.components.DetailsPage.options.fullScreenShowThumbnail)
    * [`.showReviews`](#configurationDefault.settings.components.DetailsPage.options.showReviews)


* * *

<a name="configurationDefault.settings.components.DetailsPage.options.showLargeAvailabilityCalendar"></a>

##### `options.showLargeAvailabilityCalendar`
Show Large Calendar
Hide or show in page availability calendar.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.DetailsPage.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [showLargeAvailabilityCalendar] | <code>Boolean</code> | Show the large availability calendar within details page content. |


* * *

<a name="configurationDefault.settings.components.DetailsPage.options.showRatesTable"></a>

##### `options.showRatesTable`
Show Rates Table
Hide or show the rates table.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.DetailsPage.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [showRatesTable] | <code>Boolean</code> | Show rates table. |


* * *

<a name="configurationDefault.settings.components.DetailsPage.options.showMap"></a>

##### `options.showMap`
Show Map
Hide or show the property location on a map.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.DetailsPage.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [showMap] | <code>Boolean</code> | Show property map. |


* * *

<a name="configurationDefault.settings.components.DetailsPage.options.showVirtualTour"></a>

##### `options.showVirtualTour`
Show Virtual Tour
If available, show virtual tour on the details page.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.DetailsPage.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [showVirtualTour] | <code>Boolean</code> | Show virtual tour. |


* * *

<a name="configurationDefault.settings.components.DetailsPage.options.promoteVirtualTour"></a>

##### `options.promoteVirtualTour`
Promote Virtual Tour
Show the virtual tour within the property slideshow.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.DetailsPage.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [promoteVirtualTour] | <code>Boolean</code> | Promote virtual tour to hero slideshow. |


* * *

<a name="configurationDefault.settings.components.DetailsPage.options.showMontageGallery"></a>

##### `options.showMontageGallery`
Show Montage Gallery

Show three images in a tile or un-check to show a single image.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.DetailsPage.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [showMontageGallery] | <code>Boolean</code> | Show the montage gallery, or a single image. |


* * *

<a name="configurationDefault.settings.components.DetailsPage.options.heroImageSize"></a>

##### `options.heroImageSize`
Hero Image / Montage Gallery Image Size

Set the image size for the details page hero image. This also applies to the montage gallery.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.DetailsPage.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [heroImageSize] | <code>Number</code> | Size for the hero image. Values can be -1, 0, 1, 2, 3, 4. Set to -1 to use default. |


* * *

<a name="configurationDefault.settings.components.DetailsPage.options.fullScreenImageSize"></a>

##### `options.fullScreenImageSize`
Full Screen Image Size

Set the image size for the full screen slideshow.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.DetailsPage.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [heroImageSize] | <code>Number</code> | Size for the full screen image. Values can be -1, 0, 1, 2, 3, 4. Set to -1 to use default. |


* * *

<a name="configurationDefault.settings.components.DetailsPage.options.fullScreenShowThumbnail"></a>

##### `options.fullScreenShowThumbnail`
Show Thumbnails in Fullscreen Gallery

Enables image thumbnails in fullscreen gallery. Galley will try to use the smallest images provided for thumbnail.

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.DetailsPage.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [fullScreenShowThumbnail] | <code>Boolean</code> | Enables or disable full screen thumbnails. |


* * *

<a name="configurationDefault.settings.components.DetailsPage.options.showReviews"></a>

##### `options.showReviews`
Show Reviews

**Kind**: static property of [<code>options</code>](#configurationDefault.settings.components.DetailsPage.options)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| [showReviews] | <code>Boolean</code> | Show reviews on details page. |


* * *

<a name="configurationDefault.realms"></a>

# `configurationDefault.realms`
Realms to override default search configuration

**Kind**: static property of [<code>configurationDefault</code>](#configurationDefault)
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| reals | <code>Array</code> | Override settings using custom realms |


* * *

