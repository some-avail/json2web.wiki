## Wiki for Json2web

If you have not done so some general information can be read on [Json2web general info](https://github.com/some-avail/json2web/blob/main/README.md)

Subjects to treat in this wiki are:
- general explanation of jester and moustachu
- explanation per module

### Jester and Moustachu

Jester is a web-server written in Nim thru which you can write server-code for a website. It exposes a DSL (domain specific language) making it easy write the server-code. (however in my opinion dsl-s can also hide relevant information and thereby obscure the inner workings, if not understood correctly). Until now I have only needed GET and POST requests, but my knowledge on webservers is little. Suffice to say that the webservers serve web-pages, either staticly or dynamicly created.

The disadvantage of web-pages is that they are allmost stateless; that is little info is maintained like in a traditional client-server-gui. Only the value of elements are fed back to the server, but the contents of elements must be regenerated in the next serving.

Helping in this comes in Moustachu. It can create place-holders in a website (moustachu-variables), in which later html-code can be substituted. Json2web (j2w) uses this pretty much. Firstly the web-page project_inner.html is substituted in project_outer.html by means of such a moustachu-variable. Secondly multiple html-elements are generated and substituted in project_inner.html by means of these moustachu-vars (in 2 or 3 curly braces). So from the webserver-perspective writing to the web-page happens thru these mous-vars, whereas reading element-values from a web-page happens thru the jester-variable request.params, in which all the control-values are stored.

Element-values together with the cookie-tunnel (later) are two ways to let the webserver (that's us) know what actions must be taken.

The request-type GET I only use initially to get the first page-load, after which I only use POST. In POST the above-mentioned element-values are returned when the page is **SUBMITted** to the webserver. You can also feed information thru a GET to server by suffixing the info to the web-address, but I haven't used that much.

### The files in Json2web

The following files are relevant:


* project_somefunction.nim, with * for Project:
  * *_startup.nim
  * *_loadjson.nim
  * *_logic.nim
* g_somegenericmodule.nim:
  * g_database.nim
  * g_db2json.nim
  * g_html_json.nim
  * g_json_plus.nim
  * g_templates.nim
  * g_tools.nim
* project_inner.html
* project_outer.html
* project_gui.json
* /public/project_sheet.css
* /public/project_script.js
* project.db

* /stored_gui_nodes/      dir is used only when persistOnDisk is chosen

***

#### project_startup.nim
As the names says the project is compiled / started from here, so this is the cause of all other happenings. Firstly a GET is processed to get the basic website. Then a POST is in the route where the real stuff happens. 
A choice must be made for the persistance-type of the gui-json-node. It can be either non-persistent, persistent in memory or persistent on disk. The first and the third option enable multi-threading, the second does not, because it uses a global variable. Depending on the program-case you have to pick one. Datajson is still a simple application which can do without persistence, but persistence may be necessary for complex guis (like with chained selects). In case of a complex offline app I would go for persistence in memory, in case of a complex web-app I would go for persistence on disk, to enable multi-threading. The persistence is set in the module datajson_loadjson.nim. When persistence is enabled, a tabID is generated to discriminate between multiple tab and their json-nodes. The tabID is left-above in the page.

Below I will discuss some code-statements that are important to the functioning of json2web / datajson.

`innervarob["dropdown1"] = g_html_json.setDropDown(gui_jnob, "All_tables", @"All_tables", 1)`

Above code fills the select/dropdown with a list of tables and views for the chosen database, but any db can be plugged under it; the code is generic (or should be untill proven otherwise). The innervarob-variable is the moustachu-object for project_inner.html and specifically called dropdown1. The return-value @"All_tables" indicates the currently selected table (or view) from the dropdown "All_tables". The value can also be called as request.params["All_tables"]

`if @"curaction" == "some-action": do that action`

The curaction-variable comes from a textarea-element, which is set when certain buttons are clicked. It enables the route-code to do specific actions, like if they were procedures within the route. 

`fieldtypesq = getFieldAndTypeList(@"All_tables")`

Above assignment shows that fields and types are retrieved from the sqlite-system-table "sqlite_master". Because it is a generic database-form, the sql-create-strings must be parsed to retrieve field and type information.

`graftJObjectToTree(@"All_tables", firstelems_pathsq, gui_jnob, createHtmlTableNodeFromDB(@"All_tables"))`

Above procedure creates a json-node in which all the data of the chosen db-table is written; this node is then grafted to the main gui-node.

`innervarob["table01"] = g_html_json.setTableDbOpt(gui_jnob, @"All_tables", showelems)`

The procedure setTableDbOpt retrieves data from the json-node gui_jnob and converts it to an html-table which is then assigned to moustachu-object "table01" in project_innner.html. The showelems-parameter is an enumeration that enables different formats of the table, like without filter, or without radio-boxes etc.

`innervarob[mousvarnamest] = g_tools.runFunctionFromClient(funcpartsta, gui_jnob)`

Above statement is the core of the cookie-tunnel; a function from the server-code is requested from the client-javascript by means of a cookie. These possible cookie-commands are checked every pass, and when present, the function is executed. The cookie-tunnel is used in Scricon, but not in Datajson, where the curaction-approach (element-value) is used. The element-value-approach is simpler, but with the cookie-tunnel more info can be sent to the server.


#### project_loadjson.nim
This module handles the loading of the json-node in which gui-elements are stored. As said before, there are 3 modes in which the json-nodes can exist:
* no persistence between route-passes; a json-file is loaded and objectified, changes can be made in the route, but are lost when the route is finished. Good for simple online gui's. Multi-threading is possible.
* persistence between route-passes in memory; a json-file is loaded and objectified, changes are remembered over route-passes in global variable. This negates the option of multi-threading. Good for complex, standalone (offline) applications.
* persistence between route-passes on disk; a json-file is loaded and objectified, changes are remembered over route-passes because they are written to disk. Multi-threading is possible. Good for complex online web-applications.

With on-disk storage the subfolder "stored_gui_nodes" is used.


#### project_logic.nim
Project-specific procedures. Currently only used for tabID-generation.


#### g_database.nim
Abstraction-layer-module for the sqlite-db thru the lib db_sqlite. This means that you can run SQL-statements without using SQL; instead by using parametrized procs.

Instead of db_sqlite there are also comparable libs like tiny_sqlite with some advantages. However db_sqlite is api-compatible with db_postgres and db_mysql, so those could be supported without to much changes (not yet tried).

To create a generic database-form Datajson accesses the sqlite-system-table called "sqlite_master" in which  meta-information is stored.


#### g_db2json.nim
Generic module to transfer data from the database to a json-object (jnob). This jnob is used separately or integrated in 
(a copy of) the json-definition (jnob). Currently a html-table-node or select/dropdown-node can be created.

#### g_json_plus.nim
Some extra functions compared to standard-module json for easier handling of json-situations.

#### g_html_json.nim
Generic module and functions to generate html-code based on an external gui-def in json-format (project_gui.json) or a derivative of that.
Remark: Do not use hyphenated element-names because they cannot be reused in javascript.


#### g_tools.nim
General functions should go in here. Currently some functions for the cookie-tunnel and a derivative (split2) of the strutils-split-function that can handle case-insensitive splits.

#### g_templates.nim
A few (experimental) templates. WithFile and some experimental timing-templates to measure the duration of functions.


#### The other non-nim files
* project_inner.html
* project_outer.html
* project_gui.json
* project.db
* /public/project_sheet.css
* /public/project_script.js


On the basis of a request the web-server sends an html-file to the client / browser. The composistion of the sendable html-file is as follows: custom elements are embedded in (the moustachu-vars of) the project_inner.html, which at its turn is embedded in (a moustachu-var of) project_outer.html.

project_gui.json is the file in which gui-elements are defined. 

project.db is the sqlite-database.

project_sheet.css is css-style-sheet that formats all html-elements and is called from project_outer.html. 

project_script.js is also referenced from project_outer.html. Javascript is important because it can catch and process events from the user who is clicking on buttons, writing text and so on. Without javascript there is only one user-event: Submit the form to web-server. Now with javascript all kinds of things can be done without sending anything to the web-server. 

However, the database is still on / behind the web-server, so database-operations must be done there. From that is perspective it usefull if javascript can run server-code. It can do that only indirectly (according to my state of knowlegde) in two ways, as allready explained:
- using element-values as indicator that something must be done. @"curaction" is the value of the textarea that I use much in Datajson to what action must be currently done in the route.
- sending a cookie with an command embedded in it. Study the javascript in Scricon to see how it can be done.

There appear to be alternative ways to communicate with the server, but I have not learned them yet. (and i must still see if they are not too cumbersome).

Thanxs all,
Joris.