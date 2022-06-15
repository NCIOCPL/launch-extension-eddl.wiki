As part of creating the EDDL Extension we also created some helper Launch Actions that can be added to a rule. These actions setup the common props, evars, events that exist on any Page Load or Click event so that you do not have to set them.

## Actions
* [EDDL Set Default Page Load Variables](#eddl-set-default-page-load-variables)
* [EDDL Set Default Click Variables](#eddl-set-default-click-variables)

## EDDL Set Default Page Load Variables
These are the common data values for Page Load events that are set from the EDDL extension (and do not need to be defined in a rule).

### EDDL Data Points to S Object
| EDDL variable | s object item |
| ------------- | ------------- |
| name | pageName |
| channel | channel |
| audience | prop7 |
| language | prop8 |
| title | prop6 |
| metaTitle | prop10 |
| publishedDate | prop25 | 
| contentGroup | prop44 |

### Prop to Evar Copies
| prop | evar |
| ---- | ---- |
| 8 | 2 |
| 7 | 7 |
| 44 | 44 |

### Events
* event1

## EDDL Set Default Click Variables
These are the common data values for Click events that are set from the EDDL extension (and do not need to be defined in a rule).

### EDDL Data Points to S Object
| EDDL variable | s object item |
| ------------- | ------------- |
| name | pageName |
| channel | channel |
| language | prop8 |

### Prop to Evar Copies
| prop | evar |
| ---- | ---- |
| 8 | 2 |

### Events
_None_

### Other
* prop4 is set to `D=pev1`
