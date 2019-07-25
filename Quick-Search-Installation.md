Rezfusion Hub offers a unique component for displaying a "quick search" form throughout the host application. While very similar to the other components, the implementation is often slightly different. Instead of a unique, singular component on the host application. A quick search component may display on the homepage, or in a sidebar throughout interior pages, or both. 

To accommodate all these use cases, the quick search component can mount itself to any number of elements. Users of Rezfusion Hub utilize CSS selectors to configure which elements mount the quick search component. This differs from the other components in that the others utilize an ID to mount themselves.

- By default the quick Search mounts to: `<div class="quick-search"></div>`

## Installation

After selecting the elements to use for mounting the quick search component and including the script bundle (the quick search component uses the same script bundle as the other components), it is best practice to ensure that the wrapping element has some width. To accommodate various element/canvas widths, the quick search component will resize itself to meet the size of the layout it is currently being mounted into.

The process of determining the layout to use first checks the wrapping element provided by the host application. In the event a width cannot be determined, occurs most frequently with `position: absolute` or `float: left/right`, the small layout is used. Once the component has mounted and received its configuration, the width of wrapping element is then re-checked and the layout will re-flow. If you experience flickering, or layout reflows, make sure to check that the element being used to mount has a width/layout before the quick search element renders.

## Context and Page Selection

Best practice for the quick-search component is to include it only on pages that do not contain the full search component or the property details page component. We've found that combining the 2 filters can create usability challenges.

The quick search works best when installed on:

* On the homepage
* Sidebars for basic pages or a blog