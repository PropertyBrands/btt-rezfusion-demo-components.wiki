## Common terms and language
This page provides a list of common terms that Rezfusion Hub documentation references. It is useful to start here to gain a top level understanding of what the system is capable of.

***

### Host Application
The application in which a set of Components will render a Booking Engine.

### Booking Engine
Point of sale system portion of the Host Application's website.

### Blueprint
Public GraphQL based API that surfaces information and availability searches from Rezfusion Hub.

### Components/Tags
JavaScript based booking engine components provided by Rezfusion Hub. Components are also commonly referred to as Tags. Each Channel is provided a set of Components to use. The behavior of these Components is also configurable per Channel, allowing fine grained control of behavior across many different applications.

### Theme
A CSS stylesheet that is automatically included by Rezfusion Hub. Themes are (optionally) applied to Channels and can be re-used across many Channels.

### Organization
The top level entity of any Rezfusion Hub account. An organization represents an "owner" for all Custom Categories, Channels, Connections, Rules, Tags, and Themes.

### Connection
A Connection represents a source of vacation rental data (more plainly, data coming _into_ Rezfusion Hub). Typically this is a third party API provider. Organizations can own many connections from different providers. Channels can surface data from many connections. A Connection is attached to a channel via a Rule.

### Item
Connections provide Items. Items represent any sort of travel product. For example:

* Some API providers only send lodging data (such as an individual unit or door number)
* Some API providers also send packaging information for other items besides lodging products. Like lift tickets or bike rentals.

### Custom Category and Custom Category Value
In order to facilitate robust data normalization across many Connections. Rezfusion Hub offers a mapping process to combine or re-name category values provided by Connections. Items are then tagged with Custom Category Values as they enter the system. Organization administrators may also configure Custom Categories to "Pass Through" values directly from the Connection. In this case, Rezfusion Hub will automatically maintain new values as they enter the system.
 
### Channel
Channels are how data is exposed to the public. Organization administrators can use which Connections and items are associated with a Channel via Rules. Channels have robust configuration for how to search and display vacation rental data via Components. Channels can also have a Theme applied to them that provides a CSS stylesheet. Advanced users may decide to exclude the stylesheet and write all their own CSS styles.

### Rule
Rules provide a mechanism for users to create subsets of properties. Rules can then be attached to a Channel to "send items live". This gives users lots of flexibility to administer which properties are deployed where. Rules can be defined in a few ways:

* Provided by a Connection - When a Connection based Rule is created, it selects _all_ items provided by a particular Connection. When new items are added, they are also added to the Rule automatically.
* Individual Items - Granular per Item based rules. There is no automated maintenance of individual item Rules, but these can be useful for creating very targeted landing pages.
* Tagged with a Category Value - Category Value based Rules are very powerful. These allow users to select properties by Amenity, Location, View, or any other category values that have been entered into the system. These types of Rules are useful if you are creating a Channel that markets a particular area or condo complex. These Rules are also self maintaining. So as Items enter the system that have these tags, or if the tags leave the system, the Rule will be automatically updated with new data.