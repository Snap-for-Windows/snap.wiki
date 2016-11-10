## Objective
This document is meant to clarify and aggregate the steps outlined at [Plugin Authoring Guidelines](https://github.com/intelsdi-x/snap/blob/master/docs/PLUGIN_AUTHORING.md) and [Plugin Best Practices](https://github.com/intelsdi-x/snap/blob/master/docs/PLUGIN_BEST_PRACTICES.md). The document will change as our understanding of plugin-authoring and best practices grows.

## Steps
1. Outline your plugin metrics
* Metrics are very easy to add in once the basic plugin structure is set up. Feel free to start out with just a few important metrics.
2. Create a repository for the plugin. The plugin name should follow the format: snap-plugin-[type]-[name]
The type can be either collector, processor, or publisher.
3. Set up the basic plugin file structure. Here is the example given in the PLUGIN_AUTHORING doc:

   snap-plugin-[type]-[name]  
   ..|--[name]  
   ....|--[name].go  
   ....|--[name]_test.go  
   ....|--[name]_integration_test.go  
   ..|--main.go  
   ..|--main_test.go  

4. Add three mandatory dependencies to [name].go file:
From PLUGIN_AUTHORING doc: "There are three mandatory packages that every plugin must use. Other than those three packages, you can use other packages as necessary. There is no danger of colliding dependencies as plugins are separated processes. The mandatory packages are:"  
     github.com/intelsdi-x/snap/control/plugin  
     github.com/intelsdi-x/snap/control/plugin/cpolicy  
     github.com/intelsdi-x/snap/core/ctypes  

If you are working on a collector plugin:
