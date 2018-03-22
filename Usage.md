# Usage
If the SGI library is loaded an event filter is in place to allow to access the object hierarchy of an
application starting by the context menu. It can be opened by **Shift+Ctrl+Right-Click** somewhere in the application.
A context menu for the object under the mouse cursor should appear. It contains action for the currenct object and
sub-menus for all child objects. Using the context menu you can go though the objects and then show more detail by
selecting *"Object info..."*. This opens the SceneGraphDialog which shows the select object in a tree on the left and
a textual representation of the object on the right. The tree also contain several *"global"* objects, like the
global application object or some useful singleton objects (like *osgDB::Registry*).

For OSG application you can press the **I** key to get the object under the mouse cursor when the OSG view has the keyboard focus. This opens the result of the intersection visitor and lists all object under the mouse cursor. Using this tool allows you to easily determine which osg::Node or osg::Drawable is responsible for the shape you seen on screen.

## Notes
SGI is indented as debugging tool. Using SGI to manipulate any data during the runtime of an
application might cause data corruption, instability or even crashes.
Within some plugins use programming-tricks to access certain data field and properties without
taking the proper channels. For example fields marked as protected are accessed in a manner not
intended by the designer of the code.