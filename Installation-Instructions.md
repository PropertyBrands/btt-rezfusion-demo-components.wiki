# Intro

Rezfusion Hub component installation is as simple as providing installing the JavaScript and CSS files on your website, and providing HTML elements for mounting the application to.

## Including Static Assets

Login to Rezfusion Hub and click "CHANNELS" in the top bar menu. From there you can either administer your organization's existing channels or create a new one. After choosing which channel to administer, click the "Compile Tag" button to see the component configuration options. 

If you haven't already compiled or published a tag, you'll do to do that first. Once you have published the components for the channel. You will be presented with 2 URLs. One for the JavaScript and one for the CSS required to bootstrap the components. 

![Compiled component URLs](https://files.slack.com/files-pri/TCGJ24M6G-FGK4VRSR4/screen_shot_2019-02-26_at_3.25.15_pm.png?pub_secret=97ae602bbb)

Next, copy and paste the URLs provided and add them to your website. Best practice is to include both assets as closely to the closing `</body>` tag as possible. CSS should be included before JavaScript to prevent a "flash of un-styled content". It is a requirement for the HTML elements the application is binding to be in the DOM *before* JavaScript bundle is included.

## Mounting the application

Rezfusion components are intelligent enough to mount themselves without developer intervention. By default, we will use the following convention:

- Advanced Search mounted to: `<div id="app"></div>`
- Item detail pages mounted to: `<div id="details"></div>`

These values are configurable per channel in Rezfusion Hub.

## Examples

This repository provides a minimalistic implementation of the component installation steps. See this HTML page for examples: https://github.com/bluetent/rezfusion-demo-components/blob/master/index.html
