
## [9.0.0] (2026-12-18)

This major release add the Table editor, Turn editor and network indexes edition.
There are also many more smaller features and improvement
### Features

* Turn Editor:
    * right click on road node open a new dialog for turn restrictions 
    * turn_restrictions keyword reserved for that. string[]
    * show nodes with turn restriction with a red stroke. 

* Table edition on bottom
    * Can edit links attributes in a table format (instead of a dialog)
    * Links
    * selected rlinks

* Routing 
    * Can now snap on rnodes or rlinks

 * ModelConfig 
    * indexingMethod ('uuid' | 'int')
    * routingMethod ('nodes'|'links')
    * speedTimeMethod ('speed'|'time')
    * linksDefaultValues (to set default values (ex: speed:100kmh))
    * rlinksDefaultValues  (to set default values (ex: speed:100kmh))
    * tripProperties (disable edition of properties when editing a link (ex: headway))
    * hints (for links/rlinks properties)
    * disableUturn  (for turn Editor: no uturn network wide)

* Schedule trips
    * can add multiple ttrip at once (with a headway) [#618](https://github.com/systragroup/quetzal-network-editor/issues/618)
    
* PT default values editions and order edition
    * PT trip/Link properties edition (set if link or trip property)
    * propertiesOrder diplay in dialog and table

* Run Parameters:
    * Add/Delete parameters directly in the app

* RoadLinks
    * filter with an input string 
    * fly to (click in side pannel)

* Scenario
    * Can now select multiple scenarios and download them. (only when no scenario is loaded)
    * Files: can rename files to add path or change the name
        * first prefix must stay unchanged (inputs/) 
        * extension must stay unchanged
        * fetch files on S3 if content is null. so old file will be delete on save and new name uploaded

* ECS
    * can chose a model tag to run (revision)

* Networks indexing
    * can index with integer instead of uuid  (take nextr available index  (link_200, link_201))
    * can change index of each links/nodes (index sill uniques). [#603](https://github.com/systragroup/quetzal-network-editor/issues/603)
    * index prefix required (node_, link_, etc)
    * uuid is like before (default behaviour) (link_wQpdPFQN9fBknkvozShFa4)

    
* units used to show units in editDialog. some baseUnits are hardcoded for computed field (ex: time in sec. if min provided, will compute it)

### changes
* PT
    * remove sticky node dialog. replace with snackbar.
    * delete pt node: merge road_link_list and anchors
    * add pt node inline: delete road_link_list and anchors
    * clone trip: delete road_link_list and anchors
    * Can move very first pt point
    * Can start a new line with a sticky node

* Schedule trips
    * creating new ttrip: startTime is the one selected. autofocus and enter on dialog.
    * add tripId in the dialog title [#614](https://github.com/systragroup/quetzal-network-editor/issues/614)

* Road
    * init rlinks length time speed (like links)

* Others:
    * Form data (links, rlinks) not sorted alphabetically anymore. disabled not at the end neither, because order can be defined.
    * Remove maxzoom on layers
    * numeric sorting for  (we had 1,10,11...2,20,21...etc instead of 1,2,3...)
        * scenarios, PT sidePanel, road sidePanel
    * can modify inputs/modelConfig.json and export to zip. Only for local config in zip.
    * add loading on run page while tags are fetching: cannot launch simulation

### bug fixes
* GTFS importer: uses calendar_dates.txt if calendar.txt is empty [#620](https://github.com/systragroup/quetzal-network-editor/issues/620)
* GTFS importer: calendar date was not converted properly to an isoDate (because of timezone) [#621](https://github.com/systragroup/quetzal-network-editor/issues/621)
* creating new line and clicking cancel was causing bug on save after.
* export anchors (for routing) as list and not a string
* new Trip (pt line) was failling when clicking cancel in the dialog
* static Links: add filtering on mount
* cap rlinks speed and time to max safe integer. mapbox has a limit of 10bytes...
* fix delete group of rlinks
* scroll to selected scenario when loading scenario page, and a scenario is selected
* roadLinks _r attributes were duplicates on import (time_r => time_r_r was added)
* Highligh line was buggy on some scenario, because there was a space in the color hex. add a  trim()
* fix loading in scenario selection. copying (and selecting) a scenario stopped the loading before it was loaded.



# Refactoring
* improve links filtering performance and overall update
* refactor of forms/inputs/dialog
* add TooltipButton component
* HighlightLink refactor
* SidePanels, MapStore, utils, spatials utils, Logs
* add possibility to type Geojson Linetring properties
* color-input component changed
* VisibleNodes are dont have a route_with added to them anymore. uses a mapbox FeatureState
* The commit to edit a link or node now uses a map<index, feature> instead of a list of features, this allows us to edit the indexes too







## [8.1.6] (2026-08-19)
### bug fixes
* check if scneario exist. prefix needed a trailling slash

## [8.1.5] (2026-08-19)
### bug fixes
* Copy scenario (and new scenario) change info.json userEmail and Date. do not touch s3 metadata anymore.

## [8.1.4] (2026-08-19)
### bug fixes
* scenario explorer reset the list when exiting a model and reclicking it
* stop polling when unloading a scenario.
* Copy scenario (and new scenario) change info.json userEmail and Date. do not touch s3 metadata anymore.

## [8.1.3] (2026-08-19)
### Changes
* Fix scenario explorer. 
    * virtual scroll fix. 
    * when adding, changing or delinting a project, just update the list, no refetch.
    * cannot sort with dates and email when its still loading.

## [8.1.2] (2026-08-13)
### Changes
* scenario list is now a virtual scroll. fetch first 10 metadata then load the rest in the background

### bug fixes
* Anchor in PT edition was disabled

## [8.1.1] (2026-08-12)
load scenario faster with metadata in info.json and _common/lock.json

### Breaking Changes
* lock scenario are now specified in a common fille _common/lock.json. This is way faster to fetch.
* scenario metadata is now specified in the info.json file. This is also way faster than finding the last modified object on s3.

## [8.1.0] (2026-08-11)
Big changes in the backend. All of the interaction with the model (step-function) are now done through the quetzal backend api.
We also support ECS (fargate), through the same api.

### Features
* ECS (fargate) api support. 
    * models can be run on a new infra for more power

* New properties dtypes
    * Can chose the dtype when creating a new property in the dialogs. (string, number, boolean, undefined)
    * add Boolean attribute type. boolean are editable in special dialog with only true and false.
    
* Road network Centroid
    * rnodes with isCentroid === true are shown in white (rnode in black).
    * usefull to add zones and connector to the road network.

* Model Config 
    * config file modelConfig.json, can be loaded in the zip under inputs/modelConfig.json to overwrite the common one

### Changes
* Change RunPayload to pass params instead of laucher_args. the backend api will create the lauch_args for Lambda or ECS
* let undefined be undefined when applying types on PT network (we had undefined => 'undefined' for String.)
* new props are initialized to undefined and not null anymore.

* roadLinks editDialog: uses rnodes types when editing rnodes. (also for the nondelitable attributes).

* Quetzal fastApi now used instead of aws CLI for stepfunction start/stop/describe/status.
* Same api endpoints are used for both infra (lambda+stepfunctions and fargate+ECS)


### bug fixes
* Road links form edition: when selecting multiple links, order was not always maintain when applying the changes on each rlinks. so changes on link_x could had been apply to link_y. [#609](https://github.com/systragroup/quetzal-network-editor/issues/609)


## [8.0.0] (2026-07-15)
This major release add do undo to network edition.

### Features
* History
    * can do / undo actions when editing PT and road networks
    * click ctrl-z and ctrl-y (or ctrl-shift-z) to undo/redo

* Display Units
    * Can specify units for editorForm. ex, Headway in minutes. Data will stay in seconds, but the values will be show in the edition form both in minutes and seconds. in modelConfig. 
  
* Model Config 
    * config file under _common/modelConfig.json.

### bug fixes
* RoadLinks: click on rnodes was creating a rlink with a==b.
* arrivals departures and road_link_list type force to undefined. so they stays as array.
* fix export zip file last modified metadata to be in the user timezone. This may not 100% work as it apparently depends on the unzip software. in my case, folders are still in UTC or something like last time I opened a file...
* add calculator on speed_r, time_r dialog. disabled length edition there,
* cut line before node: was not changing link_sequence

### Changes.
* moved attributesChoices.json values to _common/modelConfig.json.
* moving nodes now move a temporary virtual line on the map.
* Links and rLinks property type (Number or String) are now parse when loading a network. first value encounter is used between number and string. This way, a number input is used for number. type should not be mixed, so I think its fair to use the first for increased performance.

* PT line hovering now show the line in yellow or blue if the line is yellow.

* can change the default road oneway in the side setting
* when editing a group of rlinks. the dialog show the number of links to edit
* add a second arrow on rlink dialog when there is _r props
* road links properties edition: reversed props are now in the same form, side to side with the non reversed one.
* Deleting reversed properties (changing from oneway True to False) now only put undefined to the props.
    * this is because there is no properties deletion / addition in the commit (history) for now.

* Fix labels on result map. for linestring, they are well offset and follows links
* Labels on result map: labels are rounded to 0 decimal for now (if number)


### Refactoring.
* major refactor of links and rlinks store to commit changes into a single pipeline to be able to undo/redo
* some refactoring. on the road and pt form to reuse functions (like the length time speed computation).
* units are from a dict (strip the #var and _r), not from defaultAttributes
* side panels CSS redo.


### performances
* add static rlink layer with low 30% opacity for PT edition. This is way faster than changing the opacity of the rlink layer, where there is a lot of paint attributes that mapbox need to rerender.
* road filtering (visible) now using mapbox filtering and simplified a lot.










## [7.2.6] (2026-07-15)
### bug fixes
* fix credential expiring

## [7.2.5] (2026-03-20)
### bug fixes
* model tag was set to null in the info.json by the front end.

## [7.2.4] (2026-03-16)
### bug fixes
* S3 client auth was falling to renew token. The problem was the new Auth method using credentials. those credentials were expiring after 1h and not after 24h like the cognito auth token.

## [7.2.3] (2026-03-13)
### bug fixes
* S3 client auth was falling to renew token.

## [7.2.2] (2026-03-03)
### changes
* change how we authenticate with S3 client as the opld method stop working with latest security updates.

## [7.2.1] (2026-01-20)
### changes
* MatrixRoadCaster now use a notebook style models like most microservices.

## [7.2.0] (2025-12-15)

## Features
* New Docs page
    * add new model specific docs page. under scenario _common/docs/ works like outputs .md.

* Import page:
    * add TreeView for inputs and outputs. Can now download a single output [#590](https://github.com/systragroup/quetzal-network-editor/issues/589)
    * can now rename a project [#597](https://github.com/systragroup/quetzal-network-editor/issues/597)

* Results:
    * add legendName to style.
    * add elevation (terrain) on result map if map layer is not light or dark.
    * can add GeoTiff to map (Raster Layer)
    * append styles (styles.json) generated by Transit microservice
    * add better markdown css (like github) for outputs aud doc .md

* Edition:
    * Add the choice to compute Time or Speed when editing Links and rlinks.[#589](https://github.com/systragroup/quetzal-network-editor/issues/589)
        * radio button in the setting (on the edition map)
        * if time selected: compute time with speed and length
        * if speed is selected: compute speed with time and length.


### changes
* _common is now reserved for scenario name and filtered out of the list.
* DarkMode in localStorage.
* Language in localStorage
* Migration pipeline with versionning was added (only style.json (preset) for now)

### bug fixes
* remove params when unloading a project
* hideNaN was not working on non polygon layers
* do not show NaN NaN on Legend
* csv table was not showing All when selecting showAll.[#596](https://github.com/systragroup/quetzal-network-editor/issues/596)
* zip output uses the scenario name. even when changed. fixed. When renamaed. used the old name. fixed
* calc speed option bug: was rouding to 0 instead of 6 like everywhere else.
* Run parameters. negative number were weird to input. fixed.
* Run parameters. Use of primary color was making it hard to read in light mode. removed.


### Refactoring
* internaly: visibleRaster rename visibleLayers (every rasters now layer)
* add TS for displaySettings (styles)
* rework legend css a little and TS
* fix css order/position of buttons on the top right of the map. (settings, layers, etc)
* quick refactoring of EditorLinks.vue to TS. all of those would need more work


## [7.1.3] (2025-08-28)
### bug fix
* last version used to debug. Env variables were added, but not added in the github deploy workflow.

## [7.1.2] (2025-08-28)
### bug fix
* Run page not loading: update libs.

## [7.1.1] (2025-07-23)
### Changes
* add dev env for all microservices.
* add env variables for microservices ARN

### bug fix
* v-list-group css was making the Trips (name) in the side panel to overflow in x

### security
* updated libs

## [7.1.0] (2025-07-21)

### Features
* Save microservices parameters (except OSM)
    folder: microservices/{serviceName}
    params.json in this folder with a version number for future migration.
    all outputs files are also there.

* Advanced parameters (hidden under "show advanced")
    * Transit microservice
    * Mapmatching microservice

* Variants (periods) to microservices 
    * Transit
    * GTFS importer (zip and web)

* Project Selection:
    * Model selection (import page) is now list and not tabs over the scenarios (2 steps selection)
    * Add last selected model to LocalStorage. Load app on this model

* Model Tag:
    * add model_tag to info.json. models will write it down. and the front will update info.json when its finish running.
    * Show current model_tag in the Run page. 

### Changes
* Refactorisation
    * OSM importer in typescript
    * GTFS importer in typescript
    * ScenarioExplorer.vue in typescript
    * ScenarioExplorer.vue and UserStore.ts (small)
    * Add types for polygon.
    * getRules function centralized

* Import GTFS use the gtfs color. if no color: use my default colors for route_type
* Do csv parsing with PapaParse. remove vueUse 
* Update quetzal transit (backend) to take period. (only run them in parallel. no Agg at the end for now...)
* GTFS importer backend as notebook (new form, like models)
* GTFS importer backend takes periods
* updated libs


### Bug Fixes
* S3 upload was not working for large object because of a recent update (large gtfs, multipart upload checksum missing).
* scenario list was not updated properly in store (using fetch list to navigate and not the actually selected model.) this could changed the list of scneario in the parameters choices.


## [7.0.2] (2025-05-26)
### Bug Fixes
* Labels on result map were not working properly.

## [7.0.1] (2025-05-09)
### Bug Fixes
* Change password was not working (was left commented)

## [7.0.0] (2025-05-08)
Major Release with A lot of code refactoring, TypeScript added and variants (periods)
### Features

* **TypeScript**  added. almost all stores in TS.
* **Variants**
    * **TC** networks (ex: speed#AM, speed#PM, etc)
    * **Roads** (ex: speed#AM, speed#PM, speed#AM_r, speed#PM_r, etc)
    * **parameters**  ex: (n_tleg_#AM) and chosing period in the step function. Can also edit and create variant params
    * **Dialogs** Can filter properties and/or variants. Added number-inputs

* **Project Description and Note**: new info.json at the root of a project.  Display info when hovering and editable for a selected project. info.json = {description: ""}
* **New Transit Microservice**
* **MapState (parallel)** support for stepfunction definition
* **Speed-time-length** dynamic calculation on roadLinks (except reversed direction _r)
* **Highligh PT**: from the left panel.
* **Password reset**


### Changes

* Maps auto center on network, no more fly from Montreal.
* When visiting result map: center on links or rlinks if its the first page loaded.
* Map (and result map) are now not under the left panel and resize well.
* remove changeBounds when click on a link
* remove default link color changes on darkMode
* stops have a lower opacity if drop_off and pickup is not 0, and not one or the other.
* Change (OD) in results column to (interactive) for properties with a json (clickable on the map)

* New Trips properties entered overwrite defaults values for next trip creation.
* Change speed-time calculation to "timeVariant". so we can have variants without having it on speed and time. (ex: headway#am,speed,time)
* Routing list: remove duplicated in road_link_list on apply.

* Change NavigationDrawer Looks and feels
* Enter on Edit Dialog and escape to confirm/cancel
* Export as zip: add compression.
* Add microservices/ folder at root (with inputs/ outputs/). microservices outputs are store there. [#582](https://github.com/systragroup/quetzal-network-editor/issues/582)
* Microservices : descritpion is a markdown with Math and ajust css a bit 


### performances

* Results layer loads faster (no more cloneDeep)
* apply properties type optimized
* simplify geometry optimized a bit


### Refactor

* All stores in TypeScript (except OSMImporter)
* UseAPI composable in TS
* RunStore using UseAPI composable
* Cleaning links store. remove newLink, newNode, defautLink
* Cleaning rlink store
* Move all actions done in Home.vue
* New Editor Dialogs for links, rlinks and OD.
* New PromiseDialog for deletion and Cloning.
* SidePanels In TS, with more direct store mutation and no emits.
* MapMatching MicroService (store and component) in TS
* MatrixRoadCaster MicroService (store and component) in TS
* EditScheduleDialog.vue in TS
* Run pages refactored to multiple components in TS
* update SCSS. @import was deprecated
* fitBounds in now a global function for any geometry type.
* change the login component to add password reset and TS



### Bug Fixes
* v-number-input was forcing int in param form (run page)

* Right click on links show hovered list and not a new mapbox request under the mouse
* sticky node was doing weird geometry sometime on the links.
* close popup on edition trip (could have a popup and select trip on left panel before)

* Preset when filtering were not properly rendered.
* Results map: show all layer properties on click. If no index: don't show nothing...
* result map bug: layer was not loading

* ScheduleEditor had a bug where departures and arrival list were not store as array: [#583](https://github.com/systragroup/quetzal-network-editor/issues/583)
* road_link_list was converted to a string (must be a list)
* add fixRoutingList on load (was added to 6.1.7)
* add default _r values if none on load. No overwrite. but if oneway==0 (its 2 way) and we habe no {prop}_r. apply prop to it.



## [6.1.7] (2025-04-08)
### Bug Fixes
* road_link_list duplicated (first == last) deleted on import


## [6.1.6] (2025-03-25)
### Bug Fixes
* Microservice page not showing tabs sometime.
* Securities updates

## [6.1.5] (2025-03-19)
### Bug Fixes
* gtfs importer zip button invisible

## [6.1.3] (2024-12-09)
### Bug Fixes
* Change New password Regex for more special characters

## [6.1.2] (2024-12-09)
### Bug Fixes
* Station label in Schedule edition was not changeable.

## [6.1.1] (2024-11-27)
### Bug Fixes
* Remove road links with a == b on import

## [6.1.0] (2024-11-26)

### Features
* **Road edition can be Cancel**: added edit button (like TC) to start editing. can cancel or save changes. This changes the roadMode trigger wich was activate when tab was selected. [#563](https://github.com/systragroup/quetzal-network-editor/issues/563)
* **Mobile version**: without edition page.  [#569](https://github.com/systragroup/quetzal-network-editor/issues/569)
* **MD file in result**: Can display a MD file in the Picture page with png at the correct place. [#553](https://github.com/systragroup/quetzal-network-editor/issues/553)
* **Labels in results layers**: can show labels in static layers
* **Edit Params hint**: can double click on hints (parameters) and edit them.
* **keep time mapmatching** api. (if true calculate Speed from time and length. if False calculate time from speed and length.) [#567](https://github.com/systragroup/quetzal-network-editor/issues/567)
* **Google API**: support in Matrix Road caster.


### Changes
* **Documentation hyperlink**: added to Toolbar.  [#561](https://github.com/systragroup/quetzal-network-editor/issues/561)
* **road nodes size**:is now dynamic with zoom.  [#564](https://github.com/systragroup/quetzal-network-editor/issues/564)
* **multiple Road popup**: fix at the bottom (its a snackbar) [#559](https://github.com/systragroup/quetzal-network-editor/issues/559)
* **Map ColorMap selector**: add preview. change list css for a list (with hover). sort choice with classic one on top.
* **Result side panel**: Features for filtering are now sorted.
* **param category info ajustable**: Change [#560](https://github.com/systragroup/quetzal-network-editor/issues/560)
* **param category info**: aff info: {"category":"aggregation", "info": "this is my category info", "params":...}. support newline[#551]
* **csv with list**: Can now show csv that contain lists.(https://github.com/systragroup/quetzal-network-editor/issues/551)
* **Params form model list**: added support for list in model. field.
* **VueJS 3.5**

### Optimization
* **road links edition**: Changing page Faster. Only apply copied Network if changes was done. 


### Bug Fixes
* Duplicate rnodes
* Translation was not working anymore with latest version of gettext (>3.0).
* bug in the dark mode (light mode en fact) of the app when I changed the global v-card to a div. revert.
* **parameters info**: is now scrollable and wont use all the page height if long.[#556](https://github.com/systragroup/quetzal-network-editor/issues/556)

## [6.0.4] (2024-10-30)
* add keepTime to mapmatching API.


## [6.0.3] (2024-10-30)
* Update Mapmatching to new API structure. 

## [6.0.2] (2024-10-28)
* security updates

## [6.0.1] (2024-09-16)
* security updates

## [6.0.0] (2024-07-03)

### Features
* **Schedule Editor**: Click on the clock button next each trip to edit them as a scheduled pattern. [#500](https://github.com/systragroup/quetzal-network-editor/issues/500)
[#525](https://github.com/systragroup/quetzal-network-editor/issues/525)
* **inputs visualization**: inputs geojson (and json matrix) are now usable in the map results. [#519](https://github.com/systragroup/quetzal-network-editor/issues/519)
* **Routing**: using the Road network in JS. [#513](https://github.com/systragroup/quetzal-network-editor/issues/513)
* **MapMatching API**: route everything on the road network with a python api microservice [#512](https://github.com/systragroup/quetzal-network-editor/issues/512)
* **GTFS web importer**: download button to get the zip file.
* **multiple choice in params**:  selection in params.json. just add multiple:true in the json. 
* **multiple PT selection**: when superposed on map. can chose wich one to edit with right click or double click. Show on map wich one will be selected on hover. [#533](https://github.com/systragroup/quetzal-network-editor/issues/533)
* **pickup dropoff type**:nodes have now a 0.7 opacity if those are not 0. [#538](https://github.com/systragroup/quetzal-network-editor/issues/538)
* **new line in params info**: can now parse \n as new line. 


### Bug Fixes
* **polling internet error**. Format AXIOS error when we lost connection for 'Network Error' 'Please check your internet connection.'
* **CRS verification**: was not perform on geojson serialization (was a regression). allow others inputs/outputs to have no crs or a bad crs.
* **edit dup trip_id**: if trying to change the trip_id to an existing one. do not let the user do it. but let them change it as the edit dialog will stay open with an error notification.
* **Load OD**: overwrite already loaded ODs. [#545](https://github.com/systragroup/quetzal-network-editor/issues/545)
* **Long scenario name**: text wrap now. so any length is readable. [#546](https://github.com/systragroup/quetzal-network-editor/issues/546)
* **upload/download polygon**: in the OSM importer. can download the drawn polygon and can upload one. [#516](https://github.com/systragroup/quetzal-network-editor/issues/516)
* **Scenario was 55**: when changing scneario, the dialog was saying 55 for scen.


### Changes

* **Side Panel eyes**: are now inverse to give the status. so eye slash if all hidden.
* **Schedule Speed edition**: disabled Speed and time when a trip is in Schdedule mode. This will not apply to group edition as you could edit both genre of trips.
* **all microservices refactored** to use the same API composable (polling for example)
* **refresh token** now valid 4 years (was 30 days). ID token is renew after 1 day (23h) in the middleware of S3 and Axios.
* **Road links and node** will now export with column ID. this is better than a deepClone (slow) when adding the ID field. it could be remove when we export.
* **refactor** SidePanels to script setup.


### Optimization
* **update Geojson Road**: using the new mapbox function to update single Geojson features. this improve performance a lot. no more rendered geojson layer.[#527](https://github.com/systragroup/quetzal-network-editor/issues/527)
* **rlinks group modification and deletion**. Do not refrsh everything, just the moidified ones.
* **SidePanels and map** rendering improved. And remove unnecessary Store mutation that was slowing down. v-if first time each sidepanel is loaded. v-show then.

## [5.3.3] (2024-07-03)

### Changes
* **Run page**: change items to a outlines box for better clarity (hint). add some padding between them.

## [5.3.2] (2024-06-26)

### Bug fixes
* **Login**: logout when the login fail

## [5.3.1] (2024-06-11)

* **multiple**: keyword in params.json. if multiple:true. can select multiple value in v-select.

## [5.3.0] (2024-05-02)

This version add The selection of road Links with a right click drag select.<br>
Logs for tje API runs and The synchronisation of model Runs.

### Features
* **Road right click selection**: can select multiple roads to edit with CTRL + right click and select in polygon with a right click drag. a click without ctrl will unselect all. [#504](https://github.com/systragroup/quetzal-network-editor/issues/504)
* **Run logs**: can now display and download logs in the Run page. (quetzal main.py was updated to write log files into /logs/ on S3. need to redockerize a model for this new feature) [#299](https://github.com/systragroup/quetzal-network-editor/issues/299)
* **Fetch Running executionUID**: when run page is mounted or run button is press. check with quenedi-backend (fastAPI) if this tuple (model/scenario) is running (another user launch it). If So, start polling this executionUID and prevent stating and saving. [#309](https://github.com/systragroup/quetzal-network-editor/issues/309)

### Changes

* add "Login" to the login button on the top right
* Change time inputs in GTFS importers for actual HTML time inputs
* creating Scenario use form (can press Enter). no more # in the name
* creating and copying a scenario will select it. if a scen already loaded. will ask to change. [#510](https://github.com/systragroup/quetzal-network-editor/issues/510)
* Can now chose a file In matrixRoadCaster to be used as Zone.
* CSV page: will not fetch are display more than 40mb csv file. return empty Table with message "too big" [#501](https://github.com/systragroup/quetzal-network-editor/issues/501)
* librairies updates


### Bug fixes

* **Running badge**: on run page now visible (loading and error on the Navigation Drawer)
* **Result Table**: was wrong, unscrolllable.
* **Calcutation when deleting node**: Speed calculation when deleting node was wrong resulting in a incorrect time calculation.
* **Step function not rendering choices**
* **French in copy scenario** was causing a signature error.
* **delete ununsed rnodes.**
* **links length is now uneditable**. You could edit it before, but it was then recomputed (with geometry) after. [#517](https://github.com/systragroup/quetzal-network-editor/issues/517)


## [5.2.4] (2024-04-17)

### Bug fixes
* **Calcutation when deleting node**: Speed calculation when deleting node was wrong resulting in a incorrect time calculation.


## [5.2.3] (2024-03-27)

Change gettext for new vue3 scripts to extract and compile.

### Bug fixes

* **Cannot edit in french**: delete nodes and other popup action were not working in french.

## [5.2.2] (2024-03-26)

### Features

* **Drop duplicated**: indexes on import. check for matching ibndex, if every features are equal. drop them

### Bug fixes

* **road nodes were duplicated**: when drawing. this caused error as we cannot load duplicated nodes

## [5.2.1] (2024-03-25)

### Changes

* **MapLegend**:mid vale with decimal if smaller than 10. [#502](https://github.com/systragroup/quetzal-network-editor/issues/502)
* aws-sdk, amplify, axios, vite and vuetify updated

### Bug fixes

* **StaticLinks**: event binding fixed when changing theme. [#498](https://github.com/systragroup/quetzal-network-editor/issues/498)

## [5.2.0] (2024-03-21)

Can now reuse nodes on import. and reuse nodes when drawing a line of moving a node (sticky nodes)

### Features

* **Sticky nodes**: when magnet mode activated (next to anchor). moving and drawing nodes will reuse existing nodes. [#494](https://github.com/systragroup/quetzal-network-editor/issues/494)
* **Fix conflict on import (index)**: drop matching links and nodes. rename indexes for non matching (but same index). Drop matching trip_id. Drop duplicate nodeIndex if their distance is <10m  [#127](https://github.com/systragroup/quetzal-network-editor/issues/127)
* **End of simulation music**: toggle added
* **Loading badge**: added (like saving) on the navigation drawer for Run and exporting.

### Changes

* added urn:ogc:def:crs:EPSG:4326 to CRS list.
* Road links width change progressively when going from static to edition.

### Bug fixes

* **notification:** translation was returning an error sometime when changing page quickly.
* **link_sequence:** was problematic when links not sorted. Sort editorLinks [#492](https://github.com/systragroup/quetzal-network-editor/issues/492)
* **Clone trips:** fix. sort links with link_sequence first [#493](https://github.com/systragroup/quetzal-network-editor/issues/493)
* **length time speed:** fixes. length and time was not calc on delete anchor and when moving a node on other trips when applying modification. Also when merging links (delete node) speed was sometime altered

### Optimization

* **Road edition**: is up to 10X faster to render the editor Links (wheen zoomed and moving). Changed turf function to a custom and faster one.


## [5.1.5] (2024-02-26)

### Changes

* **Build and deploy** From tag and not merge on master.

## [5.1.4] (2024-02-26)

### Changes

* **Amplify:** changed to v6 for the build and deploy github action (that was not the bug, but fine.)
* **Add PR template:**
* **Build and deploy** with github action. secrets (.env.production) are in the repon secrets now. (config-secret.sh not working.)
* **version number** removed from .env  ($npm_package_version not working on github action). read package.json version number directly.

## [5.1.3] (2024-02-23)

No changes. Test for the deploy github Action

## [5.1.2] (2024-02-21)

### Changes

* **Speed rounded to 6 decimals:** Importing a quenedi network changed time on some links some time because of the poor speed precision.

## [5.1.1] (2024-02-19)

### Bug fixes

* **new password:** was not possible to set as the button was always loading.

## [5.1.0] (2024-02-15)

PT Links speed, length and time are correlated.
Changing speed will change the time, while changing length or time will change the speed.
As usual. length is computed with the Linestring geometric length, so moving a node, adding an anchor
or drawing will change the length and time.`<br>`
Those are also computed on import when files are imported.`<br>`
length is geometry length and time computed with speed. if no speed, use 20kmh.

### Features

* **Computed Speed:** speed on each link. change speed on a group to change every Links time. [#466](https://github.com/systragroup/quetzal-network-editor/issues/466)
* **Map style selector** select a map style (sattelite and more). [#468](https://github.com/systragroup/quetzal-network-editor/issues/468)
* **duplicate without reverse trip** add a checkbox for reverse when clicking duplicate and reverse on a PT Trip.. [#472](https://github.com/systragroup/quetzal-network-editor/issues/472)
* **3D mode on all map**: right click to pan. not only with extrusion result maps.
* **Search bar for Trips**:added a seach bar for TripId. change behaviour when there is too much to filter. now the filter is applied and it display that there is nothing to display instead of not applying the filter and pushing a notif. This is simpler with the new search string. [#476](https://github.com/systragroup/quetzal-network-editor/issues/476)
* **Parallel step function**: handle in the front. It will be display as a single Step (ex: (2) step 1 | step 2) [#475](https://github.com/systragroup/quetzal-network-editor/issues/475)

### changes

* **Sorting v-select** most select field (ex: side panel filter choices) are now sorted.
* **OD name set to index** while create. name is populated with index. it is also now the default filter.
* **links time and length** are computed when imported. length is geometry length and time computed with speed. if no speed, use 20kmh.

### Bug fixes

* **Edit Link when road mode**: bug when a double click would start editing PT links while on road mode. It would be impossible to quit this edition mode as tabs are disabled .
* **cannot duplicate and revserse when editing**: The non edited version were clone. as it is not what we want, the button is simply disabled when we edit a line. (save then duplicate) [#469](https://github.com/systragroup/quetzal-network-editor/issues/469)
* **New (and copy) scenario user email** Changed MetaData of copied scenario on S3 for the userEmail (the one who click copy or new). [#449](https://github.com/systragroup/quetzal-network-editor/issues/449)
* **delete files on s3** when deleting a otherFiles (inputs/outputs) delete them on s3 when saved. [#473](https://github.com/systragroup/quetzal-network-editor/issues/473)
* **remove legend** when the range is NaN NaN (ex: using a attributes that is a color). [#477](https://github.com/systragroup/quetzal-network-editor/issues/477)
* **Static layer order** was not maintained when the map was changed or dark mode toggle. it is now fixed.
* **Fix traduction** in script setup components, gettext in script was not working.
* **OD creation** fix left click drag stopping the drawing process. fix a bug where the OD drawing was still active when changing mode (ex: going to road while a OD was beeing drawn.)
* **Copy project** : bug where we had random files on s3 (ex: ./styles.json). now. files starting with ./ are ignore in the copy. This is also fixed in the back. no more ./styles.json
* signin Dialog not shaking more than one time. add loading to button when waiting auth api response (aws-sdk).

## [5.0.4] (2024-01-24)

### Bug fixes

random tripId were selected when editing a trip and confirming. [#474](https://github.com/systragroup/quetzal-network-editor/issues/474)


## [5.0.3] (2024-01-23)

### Bug fixes

date picker invisible in light mode

## [5.0.2] (2024-01-22)

### Security patch

vitejs => 5.0.21

## [5.0.1] (2024-01-19)

### Bug fixes

add middleware on both axios and aws-client to check if token is expired (logout and prompt user to login).


## [5.0.0] (2024-01-15)

# What's Changed

This version is almost a complete rewrite as we upgraded to Vue3 and th composition api. [#193](https://github.com/systragroup/quetzal-network-editor/issues/193)`<br>`
The most notable library changes:

- Vue 2 -> Vue 3
- Vuex -> Pinia
- Vuetify 2 -> Vuetify 3
- aws-sdk 2 -> aws-sdk 3
- Webpack -> ViteJS
- Fontawesome 5 -> Fontawesome 6
- Mapbox-gl 2 -> Mapbox-gl 3
- Vue-mapbox -> Vue-mapbox3

### Features

* **Static Layer order:** Can now change the order of the visible layer by dragging. It is not the click order but the actual list order that defined the order on the map now.
* **Zoom on images:**  added a page scaling on the bottom right of the image page [#454](https://github.com/systragroup/quetzal-network-editor/issues/454)
* **Project list:**  cloud project selection is now on the Import page [#457](https://github.com/systragroup/quetzal-network-editor/issues/457)
* **Preset download :** Preset can now be downloaded in the side panel of the result page. (like links, rlinks and OD).   [#455](https://github.com/systragroup/quetzal-network-editor/issues/455)
* **Other files delete:** other files can now be deleted in the import page. [#455](https://github.com/systragroup/quetzal-network-editor/issues/455)
* **Erase All button:** Erase all button (import page) will erase all in a project without logging out of it. You can now deselect a loaded project by clicking on it. [#460](https://github.com/systragroup/quetzal-network-editor/issues/460)

### Optimization

note: the improvement on geojson layers (PT,road,result,static) drastically improve the memory consumption and fix most instance of crash with large project. `<br>`
For example, a large project with PT and road links visibles uses 400Mb instead of 2.8Gb.

* **Download Speed:** other files are only fetches when needed. This improve a project load time (from the cloud). This includes geojson layer, csv and png. This also optimize the ram used. [#410](https://github.com/systragroup/quetzal-network-editor/issues/410)
* **Upload speed:** MD5 hash faster to skip the updload of a unchanged file.
* **Scenario list:** List of scenarios fetch faster. The Emails adress was the bottleneck. They are added as they are fetch after the list. [#462](https://github.com/systragroup/quetzal-network-editor/issues/462)
* **Road Links:** Splitted into Static and Editable. There is no more watcher on both of them. The map is updated manually with each action (i.e. zoom, change visible, edit, draw, ect)
* **PT Links:** There is no more watcher on Static Links. The map is updated manually with each action (i.e. change visible)
* **Results Links:** There is no more watcher on it. The map is updated manually with each action (i.e. change visible, apply settings, etc.)
* **Static Links:** There is no more watcher on it. the layer is static and never change.
* **CSV page:** Only the visible value are rendered. New values are fetch (from ram) as we change page or change filter. There is also the used of a webWorker to parse the csv.


# Previous Changelogs and dev Changelog
* [7.2 CHANGELOG.md](https://github.com/systragroup/quetzal-network-editor/blob/master/changelogs/CHANGELOG-7.2.md) (2025-07-23 - 2025-12-04)
* [7.1 CHANGELOG.md](https://github.com/systragroup/quetzal-network-editor/blob/master/changelogs/CHANGELOG-7.1.md) (2025-05-08- 2025-07-16)
* [7.0 CHANGELOG.md](https://github.com/systragroup/quetzal-network-editor/blob/master/changelogs/CHANGELOG-7.0.md) (2025-01-14 - 2025-04-29)
* [6.1 CHANGELOG.md](https://github.com/systragroup/quetzal-network-editor/blob/master/changelogs/CHANGELOG-6.1.md) (2024-09-06 - 2024-11-26)
* [6.0 CHANGELOG.md](https://github.com/systragroup/quetzal-network-editor/blob/master/changelogs/CHANGELOG-6.0.md) (2024-05-03 - 2024-09-03)
* [5.3 CHANGELOG.md](https://github.com/systragroup/quetzal-network-editor/blob/master/changelogs/CHANGELOG-5.3.md) (2024-03-28 - 2024-05-02)
* [5.2 CHANGELOG.md](https://github.com/systragroup/quetzal-network-editor/blob/master/changelogs/CHANGELOG-5.2.md) (2024-02-15 - 2024-04-17)
* [5.1 CHANGELOG.md](https://github.com/systragroup/quetzal-network-editor/blob/master/changelogs/CHANGELOG-5.1.md) (2024-01-16 - 2024-02-26)
* [5.0 CHANGELOG.md](https://github.com/systragroup/quetzal-network-editor/blob/master/changelogs/CHANGELOG-5.0.md) (2024-01-15 - 2024-01-24)
* [4.11 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/4.11.0) (2023-11-08)
* [4.10 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/4.10) (2023-10-16)
* [4.9 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/4.9.0) (2023-08-22)
* [4.8 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/4.8.0) (2023-07-28)
* [4.7 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/4.7.0) (2023-06-28)
* [4.6 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/4.6.0) (2023-06-08)
* [4.0 - 4.5 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/4.5.0) (2023-06-01)
* [3.0 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/v3.0) (2023-02-28)
* [2.7 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/v2.7) (2022-11-25)
* [2.6 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/v2.6) (2022-11-10)
* [2.5 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/v2.5) (2022-10-31)
* [2.4 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/v2.4) (2022-10-20)
* [2.3 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/v2.3) (2022-10-14)
* [2.2 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/v2.2) (2022-10-06)
* [2.1 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/v2.1) (2022-09-21)
* [2.0 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/v2.0) (2022-09-16)
* [1.0 Release](https://github.com/systragroup/quetzal-network-editor/releases/tag/V1) (2022-09-14)