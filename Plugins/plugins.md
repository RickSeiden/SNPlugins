# Exaxmple plugins

## plugin-snc-menu.json
Adds to the right-click menu of a scripting field, such as the scripts in a business rule.  When you right click on the name of a script include that ends in SNC (IncidentSNC) it adds an option to go to the non-SNC version (Incident). When you right click on a script include that doesn't end in SNC (KBAjax), makes a REST call to see if an SNC version (KBAjaxSNC) exists, and if so, adds an option to go to the SNC version.

## plugin-hide-elements
This is a demo of how to hide elements.  It currently hides the Discuss button and the notification that your update set is changed that you get after you change your update set.

Other elements can be added to this script using [getWaitFor](../docs/SNPlugins.md#snpluginsgetwaitforel).

## plugin-check-for-json and plugin-sncpluginutils
These two combine quite a few elements.  `plugins-sncpluginutils` demonstrates the Library functionality of SNPlugins.  It's a weak use case for it, but it does show how you can build your own classes to reuse across multiple plugins.

`plugin-check-for-json` demonstrates making the g_form object availble to an SNPlugins script, using the g_form object as you would in a client script, and adding an element to the form to perform an action. In this case a JSON label next to the labeles of fields that contain valid JSON.  Clicking on the JSON label will launch a popup window containing the formatted JSON.  Think of it like the XML icon you see when looking at an XML field, such as Payload on an update record.