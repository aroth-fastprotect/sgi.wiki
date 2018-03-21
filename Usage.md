# Usage
If the SGI library is loaded an event filter is in place to allow to access the object hierarchy of an
application starting by the context menu. It can be opened by **Shift+Ctrl+Right-Click** somewhere in the application.
A context menu for the object under the mouse cursor should appear. It contains action for the currenct object and
sub-menus for all child objects. Using the context menu you can go though the objects and then show more detail by
selecting *"Object info..."*. This opens the SceneGraphDialog which shows the select object in a tree on the left and
a textual representation of the object on the right. The tree also contain several *"global"* objects, like the
global application object or some useful singleton objects (like *osgDB::Registry*).