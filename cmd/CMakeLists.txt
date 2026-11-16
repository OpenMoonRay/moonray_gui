# Copyright Contributors to the MoonRay project.
# SPDX-License-Identifier: Apache-2.0
# https://github.com/OpenMoonRay

if(BUILD_QT_APPS)
    find_package(Qt5 REQUIRED
        COMPONENTS
            Core
            Gui
            OpenGL)
    add_subdirectory(moonray_gui)
endif()

add_subdirectory(moonray_gui_v2)
