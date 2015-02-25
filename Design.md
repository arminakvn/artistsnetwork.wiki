##

[Marionette] (http://marionettejs.com) provides a modular architecture for the application, and is used in addition to [Backbone] (http://backbonejs.org) as the application's framework. See the application structure:  

* Application routers/controllers are defined [here] (../blob/master/app/lib/router.coffee)
* The views are structured as:
* Application layout contains NetworkView which has two regions: 
* bios and graph region: Each region is assigned to it's associated views/modules, GraphView and BiosView, which listens to/and can trigger events (using a vent.aggregator method) of the application object itself.
* D3 force layout is defined in [GraphView] (../blob/master/app/views/GraphView.coffee).

![armory_network_app_design](https://github.com/arminakvn/artistsnetwork/blob/master/docs/armory_network_app_design.png)