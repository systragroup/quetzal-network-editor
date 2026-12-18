## [9.0.0] (2026-12-18)
 renamed 9.0 instead of 8.2 as there are many new features and its a really big push
## [8.2.u] (2026-11-25)
### changes
    * remove sticky node dialog. replace with snackbar.
    * load ModelConfig before networks. need to save the attributes order now to sort when parsing network
### bug fixes
    * creating new line and clicking cancel was causing bug on save after.
## [8.2.t] (2026-11-23)
### Features
    * routing on nodes or links
    * routingMethod in modelConfig and in parameters
    * speedTimeMethod in modelConfig
### changes
    * delete pt node: merge road_link_list and anchors
    * add pt node inline: delete road_link_list and anchors
    * clone trip: delete road_link_list and anchors
### bug fixes
    * export anchors (for routing) as list and not a string


## [8.2.s] (2026-11-23)
### Features
    * Schedule trips: can add multiple ttrip at once (with a headway) [#618](https://github.com/systragroup/quetzal-network-editor/issues/618)
### bug fixes
    * GTFS importer: uses calendar_dates.txt if calendar.txt is empty [#620](https://github.com/systragroup/quetzal-network-editor/issues/620)
    * GTFS importer: calendar date was not converted properly to an isoDate (because of timezone) [#621](https://github.com/systragroup/quetzal-network-editor/issues/621)
    

## [8.2.r] (2026-11-20)
### Features
    * PT default values editions and order edition
    * PT trip/Link properties edition (set if link or trip property)
    * propertiesOrder in modelConfig
    * linksDefaultValues in modelConfig
    * rlinksDefaultValues in modelConfig
### changes
    * can modify inputs/modelConfig.json and export to zip. Only for local zip. cloud models should use the global model config on s3, so we cannot save a modelConfig per scenario.
    * Form data (links, rlinks) not sorted alphabetically anymore. disabled not at the end neither, because the order can be set.
    * Can hide disabled properties in the links tables

### bug fixes
    * new Trip (pt line) was failling when clicking cancel in the dialog
    * bottom table was not oppening properly 

## [8.2.q] (2026-10-14)
### changes
* Remove maxzoom on layers
* Can move very first pt point
* Can start a new line with a sticky node

## [8.2.p] (2026-10-08)
### bug fixes
* revert back baseUnits to a global records. was not working well with variant

## [8.2.o] (2026-10-07)
### Features
* tripProperties in modelConfig. this disable edition of properties when editing  link (ex: headway)

## [8.2.n] (2026-10-07)
### changes
* Scenario explorer: only show checkboxes when clicking on bottom one

### bug fixes
* static Links: add filtering on mount

## [8.2.m] (2026-10-06)
### Features
* Table edition on Links and rLinks
* disableUturn in modelConfig (for turn Editor)
* hints in modelConfig to set custom hints on links/rlinks properties

### changes
* color input changed
* lot of refactoring to reuse inputs / forms on both table and dialog.

### Performances
* improve links filtering performance and overall update


## [8.2.l] (2026-09-16)
### Bug fixes
* cap rlinks speed and time to max safe integer. mapbox has a limit of 10bytes...
* fix delete group of rlinks

### changes
* init rlinks length time speed (like links)
* add loading on run page while tags are fetching. cannot launch simulation


## [8.2.k] (2026-09-04)
### Features
* Add parameters
* Delete parameters

# Refactoring
* refactor of forms
* add TooltipButton component

## [8.2.j] (2026-09-04)
### Features
* can filter RoadLink with an input string 
* can click on a road link (side panel) and fly to it

### changes
* numeric sorting for  (we had 1,10,11...2,20,21...etc instead of 1,2,3...)
    * scenarios, PT sidePanel, road sidePanel

# Refactoring
* HighlightLink refactor
* SidePanels, MapStore, utils, spatials utils, Logs


## [8.2.i] (2026-09-04)
### Features
* Turn Editor:
    * turn_restrictions keyword reserved for that. string[]
    * show nodes with turn restriction with a red stroke.
# Refactoring
* some refactoring wasw done along this new component.
* add possibility to type Geojson Linetring properties

## [8.2.h] (2026-09-02)
### Features
* Can now select multiple scenarios and download them. all action disabled when doing so. can only be performed when no scneario are selected.

### changes
* ScheduleEditor: add tripId in the dialog title [#614](https://github.com/systragroup/quetzal-network-editor/issues/614)
### bug fixes
* scroll to selected scenario when loading scenario page, and a scenario is selected

## [8.2.g] (2026-09-02)
### bug fixes
* roadLinks _r attributes were duplicates on import (time_r => time_r_r was added)

## [8.2.f] (2026-08-28)
### changes
* move departures, arrivals, road_link_list out of default attributes but a list of reserved name/types. we still used their defined tag when adding the value, reading the value in a file, but we dont show them if not present (as defaultAttributes) in dialogs.

## [8.2.e] (2026-08-27)
### changes
* improve Schedule dialog. creating new ttrip: startTime is the one selected. autofocus and enter on dialog.

## [8.2.d] (2026-08-26)
### Features
* modelConfig: units used to show units in editDialog. some baseUnits are hardcoded for computed field (ex: time in sec. if min provided, will compute it)
### bug fixes
* indexing method: adding a road node inline was creating duplicates index (for int)

## [8.2.c] (2026-08-25)
### Features
* Files: can rename files to add path or change the name
    * first prefix must stay unchanged (inputs/) 
    * extension must stay unchanged
    * fetch files on S3 if content is null. so old file will be delete on save and new name uploaded

## [8.2.b] (2026-08-20)
### bug fixes
* Highligh line was bugg on some scenario, because there was a space in the color hex. add a  trim()
* fix loading in scenario selection. copying (and selecting) a scenario stopped the loading before it was loaded.
### Changes
* VisibleNodes are dont have a route_with added to them anymore. uses a mnapbox FeatureState

## [8.2.a] (2026-08-20)
### Features
* ECS: can chose a model tag to run (revision)
* indexingMethod = 'uuid' | 'int' in modelConfig
    * with int. when creating a links, node, trip. the next available index will we used (link_200, link_201).
    * uuid is like before (default behaviour) (link_wQpdPFQN9fBknkvozShFa4)
* indexes edition for links and rlinks. [#603](https://github.com/systragroup/quetzal-network-editor/issues/603)
    * can change index of each links/nodes if available.
    * index prefix required (node_, link_ etc)

### Changes
* The commit to edit a link or node now uses a map<index, feature> instead of a list of features, this allows us to edit the indexes

### bug fixes
* schedule editor was not deleting the schedule properly anymore.