# SNPlugins

**[NOW PUBLISHED ON THE CHROME STORE](https://chromewebstore.google.com/detail/snplugins/phnegldlndamckegkbmkboofmmjjghpk)**

**AI Disclosure:** This was written with the aid of Gemini.

SNPlugins is a "plugin management system" of sorts. The Chromium based extension allows you to create JavaScript code segments that run inside of ServiceNow without making any changes to the instance.

SNPlugins is **not** a replacement for [SNUtils](https://snutils.com/). SNPlugins is **not** meant to "compete" with SNUtils.  I use SNUtils every day at work, and believe it is an incredible tool.  Anything that is done in SNPlugins could be incorporated into SNUtils, and very well may be in the future.

SNPlugins is meant to give you the opportunity to write code snippets that do things other tools, like SNUtils, don't currently do.

##### Current Features



* Inserting an element via a config JSON Object (see below)
* Hiding an element on the page
* Accessing g\_form
* GET REST calls to retrieve data
* Standardized console logging (Starts with "[SNPlugins]" so it's easier to find in the flood of messages)
* Finding an element via the developer tools console
* Library plugins that don't directly act, but can be called from other plugins
* Export all plugins to a JSON file
* Export a single plugin to a JSON file
* Import plugins from a JSON file
* Enable and disable the extension without using Extensions Manager



##### Finding an element

Because ServiceNow uses shadow roots and iframes, it can be difficult to find the element you want to work with.  To help with this, the SNPlugins API has a getWaitFor function. To use it, open the developer tools in your browser, and press Control-Shift-C (sorry, Mac, I don't know) then select your element on the ServiceNow page.



Once selected, in your browser, enter:



top.SNPlugins.getWaitFor($0)



SNPlugins will give you a text string that you can use to hide or otherwise work with that element.



##### The basic plugin

The most basic plugin is given to you when you click the New button to start a new plugin

```
SNPlugins.onRouteChange(async () => {
  const record = SNPlugins.getRecord();
  if (!record || record.isWorkspace) return;
});
```
Your code goes after the if statement.


#### API Documentation

[Full API documenation](docs/SNPlugins.md) is availalbe in the docs folder.

#### Example Plugins

A few example plugins have been added to the [Plugins](./Plugins/) folder.  More plugins will come, and as/if plugins are contributed, they will be added there.
