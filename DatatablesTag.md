## Introduction

A tag that renders a DataTables powered html table. This tag is based on the [[DataTables plugin|https://datatables.net/]].

For custom locals use the [[head tag|HeadTag]].

NOTE : this plugin come with json translation files embedded within the jar. Although they come from DataTables official site, some of these translations are incomplete. More info [there](https://datatables.net/manual/i18n).

Basically, this tag binds his attributes to DataTables initialization parameters. So it's highly recommended to have a look to Datatables official [manual](https://datatables.net/manual/index), [examples](https://datatables.net/examples/index) and [reference](https://datatables.net/reference/index) in order to understand how this library works.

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
