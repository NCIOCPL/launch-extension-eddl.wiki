# Event Driven Data Layer (EDDL)
So technically a EDDL should abstract out any type of event that is raised from what would need that information. Developers push events onto the EDDL (e.g. a button click and the information about the button), and anything can subscribe and react to those events. (e.g. Analytics tracking event and a separate audience segmentation event) We will be building a much more focused (and therefore simpler) EDDL *for analytics*.

Additionally an EDDL should be available for use as soon as the page loads, and queues up events until the analytics portion is ready.

It looks like in many implementations, a "page load event" is not an event, but just data pushed onto the array. Infact the implementations appear that you can just keep pushing data into the context until the "cows come home." Each event that fires will push up everything

## Solution

The EDDL will be implemented within the scope of Adobe Launch. Meaning the code will live in Launch, that way we have easy access to things like _satellite.track() and if we move to async loading of Launch, then we should not have any race conditions. 

This will be created as a Launch extension so that we can more easily update the code. The extension will initialize the Launch extension on load of the Launch library - no rule will be required to initialize the EDDL.

The EDDL object will be `window.NCIDataLayer`. Events can be dispatched by calling `window.NCIDataLayer.push(evtinfo)`. To be clear, the final goal is that all analytics calls will be done by 

### Event Properties

There will be two general types of events:
* PageLoad - This is a page load event. When this event is dispatched, the EDDL will hold onto the information about the page so it can be incorporated into data payload of the Other event types. 
* Other - This is for any other type of event. (Click events)

The event types indicate to the EDDL how to handle the events. However, we need to also provide an event name for triggering the Launch rules. So every event will need to also have an Event Name, which will be the Identifier to use for the Direct Call Rule in Launch.

Finally each event will have some sort of data payload. This will differ between page loads and other event types.

#### Page Load Event Data

```
window.NCIDataLayer.push({
  type: 'PageLoad',
  event: '<EVENT_NAME>',
  page: {
    name: "",
    title: "",
    metaTitle: "",
    language: "",
    type: "",
    audience: "",
    channel: "",
    contentGroup: "",
    publishedDate: Date
    additionalDetails: {}
  }
})
```

| Property                    | Description |
| --------------------------- | ----------- |
| event                       | The name of the event. This is the Direct Call ID. e.g. ContentPageLoad |
| page.name                   | The analytics Page Name. Which should be the host and path of either the canonical URL or the browser URL. |
| page.title                  | The title of the page. This currently is the browser_title field from the CMS, aka the short title. This is not the contents of the h1 tag on the page |
| page.metaTitle              | The contents for the `<title>` tag. |
| page.language               | `english` if the page is in English, or `spanish` if the page is in Spanish |
| page.type                   | The CMS content type of the page. |
| page.audience               | The audience of the page. This expects either `Patient` or `Health professional`. |
| page.channel                | The channel for the page. This usually has something to do with the section of the site... |
| page.contentGroup           | The content group for the page, e.g. `CancerCurrents` for the Cancer Currents blog content |
| page.publishedDate          | The date the page was published. This is posted date for our content. The value should be a Date |
| page.additionalDetails      | Any additional data for this page. Maybe number of results, page number, etc. |

#### Other Event Data


```
window.NCIDataLayer.push({
  type: 'Other',
  event: '<EVENT_NAME>',
  linkName: '<SOME_IDENTIFIER',
  data: {

  }
})
```
| Property                    | Description |
| --------------------------- | ----------- |
| event                       | The name of the event. This is the Direct Call ID. e.g. ButtonClick |
| linkName                    | The debugging linkname that this event represents. Making this different from event since there could be one launch rule, (e.g. ButtonClick) that is going to handle the same data elements, but with different elements application triggers. This can cut down on the number of launch rules, but still let us know what element was sending the click. |
| data                        | The data for the event. This is free form and whatever is needed by the click event. |

>**_NOTE:_** While a developer only sends the data for the click, the Direct Call event would get the full page object along with the click data and link name.

### Process Flow
`FrontEndCode: Raise Event -> Launch: [ EDDL -> _satellite.track('EDDL:<EVENT_NAME>', data) -> Launch Direct Call Rule -> Adobe Analytics Extension ] -> Adobe Analytics Server: metrics.cancer.gov`
(TODO: Make Diagram)

### EDDL Implementation Logic
The Rule will replace the array's push function with a custom function that will dispatch the events as they occur. (Obviously dispatching any events that may have been fired before the rule was add) 

The logic will be something like:
```
  if (eventObject.type === 'PageLoad') {
    // Current page is defined OUTSIDE the scope of this function,
    // it should be global to the module.
    currentPage = eventObject.page;
    _satellite.track('EDDL:' + eventObject.event, eventObject.page);
  } else {
    _satellite.track('EDDL:' + eventObject.event, {
      page: currentPage,
      data: eventObject.data
    });
  }
```

### Access EDDL in CGov Digital Platform
While the implementation of the EDDL will be in Adobe Launch, the CGDP front-end will have a helper function to dispatch events that will push into the data layer. This will reduce issues with breaking the data layer, or providing invalid data.

### Accessing it elsewhere
If you cannot use the CGDP code for some reason, the common pattern to ensuring the EDDL is available is the following:
```
window.NCIDataLayer = window.NCIDataLayer || [];
```

NOTE, please don't do it needlessly. For example if you have a module that will be making use of it, make it the first thing the module does, do not put it inside of a function that would be called multiple times...

GOOD:
```
import {foo} from 'bar';

window.NCIDataLayer = window.NCIDataLayer || [];

export const doSomething = (data) => {
  window.NCIDataLayer.push({
    ...
  });
}
```

BAD:
```
import {foo} from 'bar';

export const doSomething = (data) => {
  window.NCIDataLayer = window.NCIDataLayer || [];

  window.NCIDataLayer.push({
    ...
  });
}
```

### Implementation for our React Apps
TBD


## Related Reading
* Launch Items
  * https://jimalytics.com/data-layers/event-driven-data-layer-eddl-demo/
  * https://webanalyticsfordevelopers.com/2019/10/15/launch-events-and-eddl-aka-jim-changed-my-mind/
    * Notes: people override push and do not use pushAndCompute. That is because Array.prototype.push exists OOB, and an array by default maintains the order of items. (So it acts as a queue)
    * Using a method like pushAndCompute would require the code that initializes the data layer to exist as soon as any javascript code runs, or else you will end up with a race condition.
  * https://www.searchdiscovery.com/solutions/partners/adobe/adobe-launch/data-layer-manager/
  * [Adobe Tech Preview](https://github.com/adobe/adobe-client-data-layer/blob/master/src/scripts/DataLayer.js)
    * I don't like this much since it mixes events, data and event handlers into the same dataLayer object. It was written WITHOUT a focus on analytics though, basically as a generic EDDL.  
* General
  * [Google Analytics Implementation](https://developers.google.com/tag-manager/devguide)
  * [Customer Experience Digital Data Layer (CEDDL)](https://www.w3.org/2013/12/ceddl-201312.pdf) - a standard for data layers that was never fully adopted. It was however what DTM followed and what a lot of blogs talking about Adobe data layers will reference.

