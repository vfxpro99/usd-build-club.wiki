
cmake/defaults/msvcdefaults.cmake
  - uncomment add_definitions("/DTBB_USE_DEBUG=1")

cmake/defaults/Packages.cmake
  - line 45: set(TBB_USE_DEBUG_BUILD ON)

Using the install:
 1. Add [PATH TO STAGE]\local\bin to %PATH%
 1. Add [PATH TO STAGE]\local\lib to %PATH%
 1. Add [PATH TO STAGE]\local\lib\python to %PYTHONPATH%

Test the build:
 1. python> from pxr import Usd

Building USD on Windows - Experimental
--------------------------------------

Install the required programs such as python and so on as above. The *build-windows.cmd*
script takes two optional arguments: *debug* to build as Debug instead of Release,
and *prereq* to build the prerequisites before building USD itself. Note that at this time,
only *release* option works.

In the project directory -
```
  git clone https://github.com/vfxpro99/usd-build-club.git
  mkdir stage
  cd stage
  ..\usd-build-club\build-windows.cmd prereq release
```
