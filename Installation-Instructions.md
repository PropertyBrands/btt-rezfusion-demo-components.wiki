Rezfusion Hub component installation is as simple as providing installing the JavaScript and CSS files on your website, and providing HTML elements for mounting the application to.

## 1. Prepping an application for install

Rezfusion Components work best when added to a full width page, with a surrounding template that contains only a header and footer. There is no technical requirement that prevent the use of contained elements. But it is often best for user experience to include the search, details page, and booking confirmation components in a full width page template.

### Known Incompatibilities

* Components are not functional inside of `iframe` elements.

### CSS Considerations

The Component library makes use `flexbox` for layouts. So avoiding `display: flex` on the wrapper of each Component is recommended. Components also prefer `box-sizing: border-box`.

## 2. Including Static Assets

Login to Rezfusion Hub and click "CHANNELS" in the top bar menu. From there you can either administer your organization's existing channels or create a new one. After choosing which channel to administer, click the "Compile Tag" button to see the component configuration options. 

If you haven't already compiled or published a tag, you'll need to do that first. Once you have published the components for the channel. You will be presented with a URL to the script that you add to the host application. 

Next, copy and paste the URL provided and add it to your website. Best practice is to include the script as closely to the closing `</body>` tag as possible. It is a requirement for the HTML elements the application is binding to be in the DOM *before* JavaScript bundle is included.

## 3. Mounting the application

Rezfusion components are intelligent enough to mount themselves without developer intervention. By default, we will use the following convention:

- Advanced Search mounted to: `<div id="app"></div>`
- Item detail pages mounted to: `<div id="details"></div>`
- Confirmation pages mounted to: `<div id="booking-confirmation"></div>`

These values are configurable per channel in Rezfusion Hub.

#### Looking for the Quick Search instructions?
There are some minor differences to how the quick search is mounted! So, we gave it its own page: [Quick Search Installation](quick-search-installation).

## Examples

This repository provides a minimalistic implementation of the component installation steps. See this HTML page for examples: https://github.com/bluetent/rezfusion-demo-components/blob/master/index.html
