# Struts2 jQuery Plugin

A Plugin for the popular java web framework struts2 to provide ajax functionality and UI Widgets based on the jQuery javascript framework.

#### [Download] (https://oss.sonatype.org/content/groups/staging/com/jgeppert/struts2/jquery/)
#### [News and Developer Blog] (https://www.jgeppert.com)
#### [Showcase] (http://struts.jgeppert.com/struts2-jquery-showcase/)
#### [Showcase Grid Plugin] (http://struts.jgeppert.com/struts2-jquery-grid-showcase/)


## Features

### AJAX support
Easy AJAX Form submission and remote call with the anchor and div tag.
Support for AJAX in the Tabs.

```jsp
<%@ taglib prefix="s" uri="/struts-tags"%>
<%@ taglib prefix="sj" uri="/struts-jquery-tags"%>
<html>
  <head>
    <sj:head/>
  </head>
  <body>
    <div id="div1">Div 1</div>
    <s:url id="ajaxTest" value="/AjaxTest.action"/>

    <sj:a id="link1" href="%{ajaxTest}" targets="div1">
      Update Content
    </sj:a>
  </body>
</html>
```

### Support for themes
Built in themes from jQuery
  * black-tie
  * blitzer
  * cupertino
  * dot-luv
  * eggplant
  * excite-bike
  * flick
  * hot-sneaks
  * humanity
  * le-frog
  * mint-choc
  * overcast
  * pepper-grinder
  * redmond
  * smoothness
  * start
  * sunny
  * swanky-purse
  * trontastic
  * ui-darkness
  * ui-lightness
  * vader
  * Your custom theme create with [jQuery ThemeRoller](http://jqueryui.com/themeroller/)

More about themes see the [[Head Tag|HeadTag]].

Use of Build in themes:
```jsp
<%@ taglib prefix="s" uri="/struts-tags"%>
<%@ taglib prefix="sj" uri="/struts-jquery-tags"%>
<html>
  <head>
    <sj:head jqueryui="true" jquerytheme="cupertino"/>
  </head>
  <body>
  </body>
</html>
```

Use of your costume theme:

```jsp
<%@ taglib prefix="s" uri="/struts-tags"%>
<%@ taglib prefix="sj" uri="/struts-jquery-tags"%>
<html>
  <head>
    <sj:head jqueryui="true" jquerytheme="mytheme" customBasepath="template/themes"/>
  </head>
  <body>
  </body>
</html>
```

### UI widgets

* [[Tabbed Panel|TabbedPanelTag]]
  * [[Tab|TabTag]]
* [[Datepicker|DatePickerTag]]
* [[Dialog|DialogTag]]
* [[Accordion|AccordionTag]]
* [[Autocompleter|AutocompleterTag]]
* [[Progressbar|ProgressbarTag]]
* [[Slider|SliderTag]]
* [[Spinner|SpinnerTag]]
* [[Menu|MenuTag]]
* [[MenuItem|MenuItemTag]]
* [[Chart|ChartTag]]
  * [[ChartData|Chart DataTag]]
* [[Grid|GridTag]]
  * [[Grid Column|GridColumnTag]]
  * [[Search a Grid|SearchGrid]]
  * [[Edit a Grid|EditGrid]]
  * [[Format a Grid|FormatGrid]]
  * [[Extra Navigator Buttons|NavigatorButtons]]
* [[Tree|TreeTag]]
  * [[Tree Item|TreeItemTag]]
* [[Button|Button]]
* [[Buttonset|Buttonset]]
* [[Richtext Editor|RichtextEditor]]
  * [[Ckeditor Editor|Ckeditor]]
  * [[Tinymce Editor|Tinymce]]
* UI interactions
  * [[Resizable|Resizable]] for Divs
  * [[Drag and Drop|DragAndDrop]] for Divs
  * [[Selectable|Selectable]] for Divs
  * [[Sortable|Sortable]] for Divs


## Installation

### How can I use the Plugin?

  * [Download](https://oss.sonatype.org/content/groups/staging/com/jgeppert/struts2/jquery/) the struts2-jquery-plugin-x.x.x.jar
  * Put it into your Classpath (WEB-INF/lib)
  * Add the Tag-Lib to your JSP `<%@ taglib prefix="sj" uri="/struts-jquery-tags"%>`
  * Place the [[HeadTag|Head Tag]] inside your html head tags

### How can I use the Plugin from Maven?

Since version 1.8.3 the plugin is found in the central Maven repository. Just add to your dependencies section:
```xml
<dependencies>
    ...
    <dependency>
        <groupId>com.jgeppert.struts2.jquery</groupId>
        <artifactId>struts2-jquery-plugin</artifactId>
        <version>4.0.1</version>
    </dependency>
    <dependency>
        <groupId>com.jgeppert.struts2.jquery</groupId>
        <artifactId>struts2-jquery-grid-plugin</artifactId>
        <version>4.0.1</version>
    </dependency>
    <dependency>
        <groupId>com.jgeppert.struts2.jquery</groupId>
        <artifactId>struts2-jquery-datatables-plugin</artifactId>
        <version>4.0.1</version>
    </dependency>
    <dependency>
        <groupId>com.jgeppert.struts2.jquery</groupId>
        <artifactId>struts2-jquery-richtext-plugin</artifactId>
        <version>4.0.1</version>
    </dependency>
    <dependency>
        <groupId>com.jgeppert.struts2.jquery</groupId>
        <artifactId>struts2-jquery-tree-plugin</artifactId>
        <version>4.0.1</version>
    </dependency>
    <dependency>
        <groupId>com.jgeppert.struts2.jquery</groupId>
        <artifactId>struts2-jquery-mobile-plugin</artifactId>
        <version>4.0.1</version>
    </dependency>
    ...
</dependencies>
```

To access SNAPSHOT builds, you need to declare the snapshot repository lookup in your pom.xml:

```xml
...
<repositories>
    ...
    <repository>
        <id>sonatype.oss.snapshots</id>
        <name>Sonatype OSS Snapshot Repository</name>
        <url>http://oss.sonatype.org/content/repositories/snapshots</url>
        <releases>false</releases>
        <snapshots>true</snapshots>
    </repository>
</repositories>
...
```