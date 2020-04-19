## Building on Windows

### Visual Studio 2017

You can build with Visual Studio by following these steps.
* Build [wxWidgets](https://www.wxwidgets.org):
  * [Download and install wxWidgets v3.1.2 from here](https://github.com/wxWidgets/wxWidgets/releases/download/v3.1.2/wxMSW-3.1.2-Setup.exe).
  * Open the solution from `build\msw\wx_vc15.sln` from the wxWidgets installation folder.
  * Build with Debug/x64 and Release/x64 configuration.
* Build [CGAL](https://www.cgal.org):
  * [Download and install Boost from here](https://dl.bintray.com/boostorg/release/1.69.0/source/boost_1_69_0.zip).
  * [Download and install CGAL 4.13 from here](https://github.com/CGAL/cgal/releases/download/releases%2FCGAL-4.13/CGAL-4.13-Setup.exe). Select 64-bits for platform.
  * Set the `BOOST_INCLUDEDIR` environment variable to the installed boost directory (by default C:\boost_1_69_0),
  * Generate the project with cmake, and build it with Debug/x64 and Release/x64 configuration.
* Build [VisualScriptEngine](https://github.com/kovacsv/VisualScriptEngine):
  * [Download the latest version of VisualScriptEngine from here](https://github.com/kovacsv/VisualScriptEngine/archive/master.zip).
  * Generate the project with cmake, and build it with Debug/x64 and Release/x64 configuration.
  * Build the `INSTALL` project for both configurations.
* Build [VisualScriptEngineWxWidgets](https://github.com/kovacsv/VisualScriptEngineWxWidgets):
  * [Download the latest version of VisualScriptEngineWxWidgets from here](https://github.com/kovacsv/VisualScriptEngineWxWidgets/archive/master.zip).
  * Set the `WXWIDGETS_DIR` environment variable to the wxWidgets installation folder (by default C:\wxWidgets-3.1.2).
  * Generate the project with cmake, and build it with Debug/x64 and Release/x64 configuration.
  * Build the `INSTALL` project for both configurations.
* Build VisualScriptCAD:
  * Set the following environment variables:
    * `WXWIDGETS_DIR`: the wxWidgets installation directory (by default C:\wxWidgets-3.1.2)
    * `BOOST_INCLUDEDIR`: the boost directory (by default C:\boost_1_69_0)
    * `CGAL_DIR`: the CGAL installation directory (by default C:\CGAL-4.13)
    * `VSE_DEVKIT_DIR`: the VisualScriptEngine development kit directory (the DevKit folder next to the generated
    * `VSEWX_DEVKIT_DIR`: the VisualScriptEngineWxWidgets development kit directory (the DevKit folder next to the generated solution)
  * Generate the project with cmake and build it.


