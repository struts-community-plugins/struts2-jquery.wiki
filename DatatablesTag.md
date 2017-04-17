## Introduction

A tag that renders a DataTables powered html table. This tag is based on the [[DataTables plugin|https://datatables.net/]].

For custom locals use the [[head tag|HeadTag]].

NOTE : this plugin comes with json translation files embedded within the jar. Although they come from DataTables official site, some of these translations are incomplete. More info [there](https://datatables.net/manual/i18n).

Basically, this tag binds it's attributes to DataTables initialization parameters. So it's highly recommended to have a look to Datatables official [manual](https://datatables.net/manual/index), [examples](https://datatables.net/examples/index) and [reference](https://datatables.net/reference/index) in order to understand how this library works.

This plugins also binds DataTables native JavaScript events to Struts 2 JQuery Plugin's topic system.

It also provide some useful Java classes, that will help you to implement server side processing (searching, paging, sorting,..) in a Struts 2 Action.

Besides this documentation, you'll find some usefull examples in the [Struts 2 JQuery Showcase App](http://struts.jgeppert.com/struts2-jquery-showcase/index.action), section widgets > DataTables.

**This plugin is quite recent, so it is subject to enhancements, API changes,
... Feel free to open a [ticket](https://github.com/struts-community-plugins/struts2-jquery/issues/new) to give your opinion on what could be improved/fixed.**

## Features

* Supports client and server side processing
* Supports AJAX and DOM datasources.
* Supports HTML5 attribute configuration
* Supports internationalization
* Supports Datatables themes. Default theme, jquery ui and bootstrap are embedded within this plugin.
* Native JS events binded to topics.
* Supports DataTables JS callbacks.
* Officials open source plugins are embedded : select, buttons,responsive,...

## Attributes
### Configuration attributes

<table width="75%">
	        <tr>
		   <th align="left" valign="top"><h4>Name</h4></th>
		   <th align="left" valign="top"><h4>Required</h4></th>
		   <th align="left" valign="top"><h4>Default</h4></th>
		   <th align="left" valign="top"><h4>Evaluated</h4></th>
		   <th align="left" valign="top"><h4>Type</h4></th>
		   <th align="left" valign="top"><h4>Description</h4></th>
	        </tr>
                <tr>
			<td align="left" valign="top">ajax</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Configuration of an AJAX Datasource for the Table. Expect a string (url), oan object(jQuery ajax like config object), or a custom function. See datatables reference for more infos</td>
		</tr>
                <tr>
			<td align="left" valign="top">autoFill</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">AutoFill plugin configuration. True to enable with defaults, JS object to enable with custom options.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">autoWidth</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Boolean</td>
			<td align="left" valign="top">Enable/disable automatic column width calculation.</td>
		</tr>
                <tr>
			<td align="left" valign="top">buttons</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Buttons plugin configuration. True to enable with defaults, JS object to enable with custom options.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">colReorder</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">ColReorder plugin configuration. True to enable with defaults, JS object to enable with custom options.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">columns</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Configuration of columns. Expect a JS array, as specified by datatables manual.</td>
		</tr>
                <tr>
			<td align="left" valign="top">columnDefs</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Other way of configuring columns. Expect a JS array, as specified by datatables manual.</td>
		</tr>
                <tr>
			<td align="left" valign="top">createdRow</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Callback for whenever as TR element is created for the table's body.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">data</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Use of a JS array as dataSource for the table</td>
		</tr>
		<tr>
			<td align="left" valign="top">datatablesTheme</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">"default"</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">the theme for DataTables.</td>
		</tr>
                <tr>
			<td align="left" valign="top">deferLoading</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">When server side processing is enabled, and initial data is already in the DOM content of the table, if this option is setted with the full dataset size, datatables will defer requesting the server until needed.</td>
		</tr>
		<tr>
			<td align="left" valign="top">deferRender</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Boolean</td>
			<td align="left" valign="top">Defers initial rendering for additional speed up of initialisation</td>
		</tr>
                <tr>
			<td align="left" valign="top">displayStart</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">0</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Number</td>
			<td align="left" valign="top">Initial page to show.</td>
		</tr>
                <tr>
			<td align="left" valign="top">dom</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">DataTables dom configuration. See DataTables offical reference.</td>
		</tr>
                <tr>
			<td align="left" valign="top">fixedColumns</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Fixed plugin configuration. True to enable with defaults, JS object to enable with custom options.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">fixedHeader</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">FixedHeader plugin configuration. True to enable with defaults, JS object to enable with custom options.
                        </td>
		</tr>     		
		<tr>
			<td align="left" valign="top">info</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Boolean</td>
			<td align="left" valign="top">enable/disable information display</td>
		</tr>
                <tr>
			<td align="left" valign="top">keys</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">KeyTable plugin configuration. True to enable with defaults, JS object to enable with custom options.
                        </td>
		</tr>       
		<tr>
			<td align="left" valign="top">lengthChange</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Boolean</td>
			<td align="left" valign="top">enable/disable paging length select</td>
		</tr>
                <tr>
			<td align="left" valign="top">lengthMenu</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">[10,25,50,100]</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Specify the entries in the drop down select for pagination.Expect a 1D array containing integer values of page length or a 2D array with first index being the page lengths and second index being the dispalyed options.</td>
		</tr>
		<tr>
			<td align="left" valign="top">ordering</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Boolean</td>
			<td align="left" valign="top">enable/disable ordering</td>
		</tr>
                <tr>
			<td align="left" valign="top">order</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">
                          [ [0,'asc'] ]
                        </td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">initial order to apply to the table. Must be an array of arrays, the inner arrays comprised of : column index to order upon, and 'asc' or 'desc' string.</td>
		</tr>
                <tr>
			<td align="left" valign="top">orderCellsTop</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Boolean</td>
			<td align="left" valign="top">Control whether DataTables should use the top (true) unique cell for a single column, or the bottom to attach the default order listener.</td>
		</tr>
                <tr>
			<td align="left" valign="top">orderClasses</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Boolean</td>
			<td align="left" valign="top">Highlight the column being ordered in the table body.</td>
		</tr>
                <tr>
			<td align="left" valign="top">orderFixed</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">ordering to be always applied to the table. See 'order' attribute for argument detail.</td>
		</tr>
                <tr>
			<td align="left" valign="top">orderMulti</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Boolean</td>
			<td align="left" valign="top">Enable/Disable multiple column ordering.</td>
		</tr>
		<tr>
			<td align="left" valign="top">paging</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Boolean</td>
			<td align="left" valign="top">enable/disable paging</td>
		</tr>
                <tr>
			<td align="left" valign="top">pageLength</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">10</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Number</td>
			<td align="left" valign="top">change the initial page length.</td>
		</tr>
                <tr>
			<td align="left" valign="top">pagingType</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">"simple_numbers"</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Pagination buttons display options.Expects a string whin can be 'numbers': page buttons number only, 'simple': previous and next buttons only, 'simple_numbers' : previous, next plus page numbers, 'full' : first previous next and last buttons, 'full_numbers' : full + numbers.</td>
		</tr>
		<tr>
			<td align="left" valign="top">processing</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Boolean</td>
			<td align="left" valign="top">enable/disable processing message</td>
		</tr>
                <tr>
			<td align="left" valign="top">renderer</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Display component renderer type.See DataTables reference for more infos.</td>
		</tr>
                <tr>
			<td align="left" valign="top">responsive</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Responsive plugin configuration. True to enable with defaults, JS object to enable with custom options.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">rowId</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Data property name that must be used to set tr elements DOM IDs.
                        </td>
                </tr> 
                <tr>
			<td align="left" valign="top">rowReorder</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">RowReorder plugin configuration. True to enable with defaults, JS object to enable with custom options.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">scrollCollapse</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Boolean</td>
			<td align="left" valign="top">Allow the table to reduce in height when a limited number of row is shown.</td>
		</tr>
		<tr>
			<td align="left" valign="top">scrollX</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">controls horizontal scrolling, can be true (auto), or any CSS unit, or any Number</td>
		</tr>
		<tr>
			<td align="left" valign="top">scrollY</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">controls vertical scrolling, can be true (auto), or any CSS unit, or any Number</td>
		</tr>
		<tr>
			<td align="left" valign="top">searching</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Boolean</td>
			<td align="left" valign="top">enable/disable searching</td>
		</tr>
                <tr>
			<td align="left" valign="top">search</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Search feature configuration. See DataTables reference for more infos.</td>
		</tr>
                <tr>
			<td align="left" valign="top">searchCols</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Define an initial search for individual columns.Expect an array of the same size as the number of columns, containing an object with 'search' and 'escapeRegex' properties.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">searchDelay</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">null</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Integer</td>
			<td align="left" valign="top">Set a throttle frequency for searching.expect an integer.
                        </td>
		</tr>
		<tr>
			<td align="left" valign="top">serverSide</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Boolean</td>
			<td align="left" valign="top">Enable/disable server side processing of searching, paginating,ordering,...</td>
		</tr>
		<tr>
			<td align="left" valign="top">stateSave</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Boolean</td>
			<td align="left" valign="top">Enable/disable state saving feature.</td>
		</tr>
                <tr>
			<td align="left" valign="top">stateDuration</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">7200</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">Integer</td>
			<td align="left" valign="top">Saved state validity duration, in seconds.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">stripeClasses</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">['odd','even']</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Sets the zebra stripe class names for the rows in the table.Expect an array of class names.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">scroller</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Scroller plugin configuration. True to enable with defaults, JS object to enable with custom options.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">select</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Select plugin configuration. True to enable with defaults, JS object to enable with custom options.
                        </td>
		</tr>
</table>

### JavaScript Callbacks

<table width="75%">
	<tr>
		<th align="left" valign="top"><h4>Name</h4></th>
		<th align="left" valign="top"><h4>Required</h4></th>
		<th align="left" valign="top"><h4>Default</h4></th>
		<th align="left" valign="top"><h4>Evaluated</h4></th>
		<th align="left" valign="top"><h4>Type</h4></th>
		<th align="left" valign="top"><h4>Description</h4></th>
	</tr>
                <tr>
			<td align="left" valign="top">drawCallback</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Callback called every time DataTables performs a draw.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">footerCallback</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Footer dispplay Callback.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">formatNumber</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Number formatting Callback.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">headerCallback</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Header display Callback.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">infoCallback</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Table summary display Callback.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">initComplete</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Initialisation complete Callback.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">preDrawCallback</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Pre draw Callback.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">rowCallback</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">row draw Callback.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">stateLoadCallback</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Callback that define where and how a saved state should be loaded.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">stateLoaded</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">State loaded Callback.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">stateLoadParams</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">State loaded - data manipulation Callback.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">stateSaveCallback</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Callback that define how the table state is stored and where.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">stateSaveParams</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">State save - Data manipulation Callback.
                        </td>
		</tr>
</table>

### Topics

<table width="75%">
	<tr>
		<th align="left" valign="top"><h4>Name</h4></th>
		<th align="left" valign="top"><h4>Required</h4></th>
		<th align="left" valign="top"><h4>Default</h4></th>
		<th align="left" valign="top"><h4>Evaluated</h4></th>
		<th align="left" valign="top"><h4>Type</h4></th>
		<th align="left" valign="top"><h4>Description</h4></th>
	</tr>
                <tr>
			<td align="left" valign="top">ajaxReloadTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics that trigger an AJAX reload.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">clearTableTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics that trigger a table clear.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">orderTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics that trigger a table order. The data attribute contains ordering params.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">pageTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics that trigger a table page change. The data attribute contains the page number.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">pageLengthTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics that trigger a page length change. The data attribute contains page length.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">redrawTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics that trigger a table redraw.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">searchTopic</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics that trigger a search. The data attribute contains searching param.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">stateClearTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics that trigger a state clear.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">stateSaveTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics that trigger a state save.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onAutoFillTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when an autoFill action has been completed.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onBeforeAutoFillTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when an auto fill action is about to be applied to the table.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onButtonActionTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when a button action has been triggered.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onColumnReorderTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when columns have been reordered by user or API.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onColumnSizingTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when column are resized.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onColumnVisibilityTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when column visibility change.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onDestroyTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired the datatable is destroyed.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onDrawTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when a draw has finished.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onInitCompleteTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired datatable initialization is complete.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onInitStartTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when initialisation started, immediately before data load.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onKeyBlurTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when KeyTable has blurred focus from a cell.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onKeyFocusTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when KeyTable has focused a cell.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onOtherKeyTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when a key event has been detected and is not handled by KeyTable.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onOrderTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when data contained in the table is ordered.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onPageChangeTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when paging is updated.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onPageLengthChangeTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when the page length has changed.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onProcessingTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when data is processed.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onProcessingErrorTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when an error occured while processing data.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onSearchTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when the table is filtered.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onStateLoadedTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when state has been loaded and applied.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onStateLoadingTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when state is beeing loaded from storage.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onStateSavingTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when column state is beeing stored.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onResponsiveDisplayTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when the details for a row has been displayed, updated or hidden.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onResponsiveResizeTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when the columns displayed by Responsive has changed due to resize.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onRowReorderTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when row have been reordered by the user, when dropping is done, but before data change is applied.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onRowReorderedTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when rows have been reordered by the user.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onDeselectTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when items have been deselected.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onSelectTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when items have been selected.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onSelectItemsTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when select items type change event.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onSelectStyleTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when select items style change event.
                        </td>
		</tr>
                <tr>
			<td align="left" valign="top">onUserSelectTopics</td>
			<td align="left" valign="top">false</td>
			<td align="left" valign="top"></td>
			<td align="left" valign="top">true</td>
			<td align="left" valign="top">String</td>
			<td align="left" valign="top">Comma separated list of topics fired when a user action cause items to be selected in the table.
                        </td>
		</tr>
</table>