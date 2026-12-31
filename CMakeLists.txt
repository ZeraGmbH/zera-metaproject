cmake_minimum_required(VERSION 3.16)

project(zera-metaproject LANGUAGES CXX)

set(QT_MAJOR_VER "5" CACHE STRING "Qt major version")
set(QTX "Qt${QT_MAJOR_VER}")

include(ZeraSuperBuild.cmake)

if (CMAKE_BUILD_TYPE STREQUAL "Debug")
    message(STATUS "QML Debugging is enabled. Please use this build only in a safe environment")
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -DQT_QML_DEBUG")
endif()

# without dependencies
set(name zenux-core)
set(deps )
add_sub_project_deps(${name} . "deps")

set(name zera-scpi)
set(deps zenux-core)
add_sub_project_deps(${name} . "deps")

set(name zera-json-helpers)
set(deps)
add_sub_project_deps(${name} . "deps")

set(name simple-parser)
set(deps zenux-core)
add_sub_project_deps(${name} . "deps")

set(name ble-playground)
set(deps zenux-core)
add_sub_project_deps(${name} . "deps")

set(name SortFilterProxyModel)
set(path extern)
set(deps )
add_sub_project_deps(${name} ${path} "deps")

set(name qhttpengine)
set(path extern)
set(deps )
add_sub_project_deps(${name} ${path} "deps")

set(name qtwebglplugin)
set(deps )
add_sub_project_deps(${name} . "deps")

set(name python-scripting-interface)
set(deps )
add_sub_project_deps(${name} . "deps")

set(name qtiohelper)
set(deps )
add_sub_project_deps(${name} . "deps")

set(name bridgefmtspihelper)
set(deps )
add_sub_project_deps(${name} . "deps")

set(name vf-gui-translation)
set(deps )
add_sub_project_deps(${name} . "deps")

set(name qtqrcodegenerator)
set(deps )
add_sub_project_deps(${name} . "deps")

# with dependencies / others depend upon
set(name vein-framework)
set(deps zenux-core zera-scpi zera-json-helpers)
add_sub_project_deps(${name} . "deps")

set(name zenux-legacy-components)
set(deps zenux-core vein-framework)
add_sub_project_deps(${name} . "deps")

set(name zera-microcontroller)
set(deps zenux-core)
add_sub_project_deps(${name} . "deps")

set(name fontawesome-qml)
set(deps SortFilterProxyModel)
add_sub_project_deps(${name} . "deps")

set(name vf-files)
set(deps vein-framework simple-parser)
add_sub_project_deps(${name} . "deps")

set(name vf-qmllibs)
set(deps SortFilterProxyModel vf-gui-translation fontawesome-qml vf-files)
add_sub_project_deps(${name} . "deps")

set(name vf-logger)
set(deps vein-framework vf-qmllibs)
add_sub_project_deps(${name} . "deps")

set(name vf-export)
set(deps vein-framework python-scripting-interface vf-logger)
add_sub_project_deps(${name} . "deps")

set(name zenux-services)
set(deps zenux-legacy-components simple-parser)
add_sub_project_deps(${name} . "deps")

set(name zera-classes)
set(deps zenux-core zera-microcontroller zera-scpi vein-framework zera-json-helpers zenux-legacy-components qtiohelper vf-logger vf-export vf-files ble-playground zenux-services)
add_sub_project_deps(${name} . "deps")

set(name com5003-lwl-bridge)
set(deps zenux-legacy-components qtiohelper)
add_sub_project_deps(${name} . "deps")

set(name zfpgatester)
set(deps simple-parser)
add_sub_project_deps(${name} . "deps")

set(name vf-debugger)
set(deps vein-framework SortFilterProxyModel)
add_sub_project_deps(${name} . "deps")

set(name zera-resourcemanager)
set(deps zenux-legacy-components)
add_sub_project_deps(${name} . "deps")

set(name zera-resource-viewer)
set(deps zera-scpi)
add_sub_project_deps(${name} . "deps")

set(name vf-declarative-gui)
set(deps vf-gui-translation vein-framework vf-logger vf-qmllibs zera-json-helpers simple-parser zera-classes qtqrcodegenerator qtwebglplugin)
add_sub_project_deps(${name} . "deps")

set(name zera-setup2)
set(deps vein-framework vf-qmllibs)
add_sub_project_deps(${name} . "deps")

set(name rest-cpp-playground)
set(deps qhttpengine zera-classes)
add_sub_project_deps(${name} . "deps")

set(name zupdate-framework)
set(deps zenux-core)
add_sub_project_deps(${name} . "deps")

