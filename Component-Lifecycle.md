The basic component lifecycle is as follows:

* Rezfusion Hub syncs property data from 3rd party APIs and normalizes it.
* Organization administrators create Channels with Rules from the API connection.
* After Channel creation is complete. Blueprint automatically exposes information for building searches and making availability requests.
* Upon creating the Channel, administrators must perform compile their tags at least once. After that, Rezfusion Hub provides Components via script URL.
* Implementors place the provided URL in their own website or host application for deployment.
* Once deployed, end users will begin seeing the rendered Booking Engine on the Host Application. When users interact with the Booking Engine. Components make API calls to Blueprint to retrieve updated search filters or to retrieve pricing.
* When an end-user selects a property to book, they are redirected to the SPS PCI Payment service. This is the only time a user is redirected out of the Host Application.
* Upon a successful transaction. Users are redirected back to the configured URL on the Host Application, and transaction information is passed into the `dataLayer` for Google Tag Manager. 

## Visualization

![Components lifecycle](https://docs.google.com/drawings/d/e/2PACX-1vS_jsPZnXbcN1hAkFmoXKcA50Bm7cFj_0ZAxXAF_fW_shU8YchJi1FNaTqyqfWrhjHTDGKymGZ5aVtd/pub?w=2523&h=1046)
[View Larger](https://docs.google.com/drawings/d/e/2PACX-1vS_jsPZnXbcN1hAkFmoXKcA50Bm7cFj_0ZAxXAF_fW_shU8YchJi1FNaTqyqfWrhjHTDGKymGZ5aVtd/pub?w=2523&h=1046)
