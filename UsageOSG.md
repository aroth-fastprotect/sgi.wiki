# Using within an OSG application
- Within the application code load the SGI by
```
    osg::ref_ptr<osg::Node> sgi_loader = osgDB::readRefNodeFile(".sgi_loader", opts);
    if(sgi_loader.valid())
        existing_scene_graph->addChild(sgi_loader);
```
- The sgi_loader node can be inserted in any place within the scene graph, but it's recommended
  to add it somewhere close to the top of the main view camera. This ensures that the SGI loader
  receives all events and can catch the event to open the SGI dialogs or context menu.
- For more details and options how to load SGI please check the osgviewer and osgviewerQt examples.
