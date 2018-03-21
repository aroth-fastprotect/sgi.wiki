# Requirements

- [[CMake|https://www.cmake.org]] Version 3.8.x or higher
- C/C++ compiler with C++11 support
- Windows, Linux (X11) or macOS
- Qt5 framework is required for the UI of SGI
- [[OpenSceneGraph|https://www.openscenegraph.org]] is required
  - Version 3.4.x and Version 3.5.x should be working out-of-the-box
  - Older versions of OpenSceneGraph might result in compile errors because of unknown types or unknown functions
- [[osgEarth|https://www.osgearth.org]] is optional; if osgEarth is not found the [[plugin for osgEarth|PluginOsgEarth]] is disabled
  - Versions 2.8 or later
- [[log4cplus|https://sourceforge.net/p/log4cplus/wiki/Home/]] is optional; without log4cplus the [[plugin|PluginLog4cplus]] is disabled
- [[osgQt|https://github.com/openscenegraph/osgQt]] is optional; if it's available the [[OSG plugin|PluginOSG]] will support the types added by osgQt.

## Compilers
A compiler with C++11 support is required to build SGI. 

The following compilers have been tested so far:
- Visual Studio 2015 and 2017
- GCC 5.x, 6.x, 7.x
- Clang 4.x, 5.x, 6.x
