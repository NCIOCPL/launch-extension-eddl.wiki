## Page Load
1. Go to the Rules screen for the property
2. Make sure your library is selected at the top
3. Click the Add Rule button
4. Enter the following information:
   * Name: `[AA]DC:EDDL:<EVENT_NAME>` where EVENT_NAME is the name of the event that is pushed onto the EDDL. For example, if someone does `window.NCIDataLayer.push({type: 'PageLoad', event: 'GlossaryApp:Load:Definition', page: {...}}` the the name of the rule should be `[AA]DC:EDDL:GlossaryApp:Load:Definition`.
   * Events:
     * Core - Direct Call
       * Extension: Core
       * Event Type: Direct Call
       * Name: Core - Direct Call
       * Order: 50 (or whatever you need it to be if order matters)
       * Settings:
         * Identifier: `EDDL:<EVENT_NAME>`
    * Conditions: None
      * If you **think** you need conditions, ask yourself is there a condition you can place on the thing that triggers this event?
    * Actions:
      * Adobe Analytics - Clear Variables
        * Extension: Adobe Analytics
        * Action Type: Clear Variables
        * Name: Adobe Analytics - Clear Variables
        * Settings: None
      * [EDDL Set Default Page Load Variables](EDDL-Launch-Actions#eddl-set-default-page-load-variables)
        * Extension: NCI OCPL Event-driven Data Layer (EDDL)
        * Action Type: EDDL Set Default Page Load Variables
        * Name: EDDL Set Default Page Load Variables
        * Settings: None
      * Adobe Analytics - Set Variables
        * Extension: Adobe Analytics
        * Action Type: Set Variables
        * Name Adobe Analytics - Set Variables
        * Settings:
          * Whatever you need that "EDDL Set Default Page Load Variables" does not provide. Most of the event data you will be looking for can be found in `%event.detail.page.additionalDetails.<SOMETHING>%`.
        * **_NOTE:_** If you, for good reasons, have nothing to set you can actually skip this step.
      * Adobe Analytics - Send Beacon
        * Extension: Adobe Analytics
        * Action Type: Send Beacon
        * Name: Adobe Analytics - Send Beacon
        * Settings:
          * Tracking: s.t(): Send data to Adobe Analytics and treat it as a page view
5. Click Save to Library

## Click Events
1. Go to the Rules screen for the property
2. Make sure your library is selected at the top
3. Click the Add Rule button
4. Enter the following information:
   * Name: `[AA]DC:EDDL:<EVENT_NAME>` where EVENT_NAME is the name of the event that is pushed onto the EDDL. For example, if someone does `window.NCIDataLayer.push({type: 'Other', event: 'GlossaryApp:Other:AZClick', data: {...}}` the the name of the rule should be `[AA]DC:EDDL:GlossaryApp:Other:AZClick`.
   * Events:
     * Core - Direct Call
       * Extension: Core
       * Event Type: Direct Call
       * Name: Core - Direct Call
       * Order: 50 (or whatever you need it to be if order matters)
       * Settings:
         * Identifier: `EDDL:<EVENT_NAME>`
    * Conditions: None
      * If you **think** you need conditions, ask yourself is there a condition you can place on the thing that triggers this event?
    * Actions:
      * Adobe Analytics - Clear Variables
        * Extension: Adobe Analytics
        * Action Type: Clear Variables
        * Name: Adobe Analytics - Clear Variables
        * Settings: None
      * [EDDL Set Default Click Variables](EDDL-Launch-Actions#eddl-set-default-click-variables)
        * Extension: NCI OCPL Event-driven Data Layer (EDDL)
        * Action Type: EDDL Set Default Click Variables
        * Name: EDDL Set Default Click Variables
        * Settings: None
      * Adobe Analytics - Set Variables
        * Extension: Adobe Analytics
        * Action Type: Set Variables
        * Name Adobe Analytics - Set Variables
        * Settings:
          * Whatever you need that "EDDL Set Default Click Variables" does not provide. Most of the event data you will be looking for can be found in `%event.detail.data.<SOMETHING>%`.
      * Adobe Analytics - Send Beacon
        * Extension: Adobe Analytics
        * Action Type: Send Beacon
        * Name: Adobe Analytics - Send Beacon
        * Settings:
          * Tracking: s.tl(): Send data to Adobe Analytics and do not treat it as a page view
            * Link Type: Custom Link
            * Link Name: `%event.detail.linkName%`
5. Click Save to Library
