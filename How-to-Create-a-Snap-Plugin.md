## Objective
This document is meant to clarify and aggregate the steps outlined at [Plugin Authoring Guidelines](https://github.com/intelsdi-x/snap/blob/master/docs/PLUGIN_AUTHORING.md) and [Plugin Best Practices](https://github.com/intelsdi-x/snap/blob/master/docs/PLUGIN_BEST_PRACTICES.md) and how it relates specifically to authoring a plugin for Windows. The document will change as our understanding of plugin authoring and best practices grows.

## Steps
1. Outline your plugin metrics  
Metrics are very easy to add in once the basic plugin structure is set up. Feel free to start out with just a few important metrics.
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

5. For each type of plugin, certain methods will need to be included in your [name].go code.  

     a. If the plugin in a **collector plugin**, you will need to include the following three methods:  
          GetConfigPolicy() (*cpolicy.ConfigPolicy, error)  
          CollectMetrics([]MetricType) ([]MetricType, error)  
          GetMetricTypes(ConfigType) ([]MetricType, error)  



# Still need to include
* What exactly is a CODEC in terms of Snap and why is it needed
* How to implement the functions specifically for each type of plugin (See PLUGIN_AUTHORING doc)
* How do we use [pluginsync with plugin](https://github.com/intelsdi-x/snap-pluginsync)
* How do we use [snap plugin utilities](https://github.com/intelsdi-x/snap-plugin-utilities) to help build snap/Do we need it?
* What exactly can glide be used for/is it useful for our plugins/if so, how do we use it?
