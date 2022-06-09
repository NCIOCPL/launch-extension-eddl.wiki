The way that analytics were implemented in the [Cancer.gov Digital Platform](https://github.com/NCIOCPL/cgov-digital-platform) introduced a number of race conditions during the migration to Launch. We mitigated these by pushing the beacon tracking event to later in the page load (DomReady). Unfortunately, the way it is implemented we can never load Launch asynchronously, which affects page loading speed. Using Launch's native tools for analytics and leveraging an Event Driven Data Layer allows us to slowly decouple the platform from the specific analytics vendor. (Also allowing the analytics team to tweak the specific tracking event data, in some cases without a platform release.) 

This Launch extension implements the EDDL, as well as rule actions for mapping common data points (props, evars, events) for click and load events. 


