# Copyright (C) 2022 The Qt Company Ltd.
# SPDX-License-Identifier: LicenseRef-Qt-Commercial OR BSD-3-Clause

cmake_minimum_required(VERSION 3.16)
project(wireframe LANGUAGES CXX)

if(NOT DEFINED INSTALL_EXAMPLESDIR)
    set(INSTALL_EXAMPLESDIR "examples")
endif()

set(INSTALL_EXAMPLEDIR "${INSTALL_EXAMPLESDIR}")

find_package(Qt6 REQUIRED COMPONENTS 3DCore 3DInput 3DQuick 3DQuickExtras 3DRender Core Gui Qml Quick)

qt_standard_project_setup()

qt_add_executable(wireframe
    main.cpp
)

set_target_properties(wireframe PROPERTIES
    WIN32_EXECUTABLE TRUE
    MACOSX_BUNDLE TRUE
)

target_link_libraries(wireframe PRIVATE
    Qt6::3DCore
    Qt6::3DInput
    Qt6::3DQuick
    Qt6::3DQuickExtras
    Qt6::3DRender
    Qt6::Core
    Qt6::Gui
    Qt6::Qml
    Qt6::Quick
)

# Resources:
set(wireframe_resource_files
    "BasicCamera.qml"
    "TrefoilKnot.qml"
    "WireframeEffect.qml"
    "WireframeMaterial.qml"
    "main.qml"
    "shaders/robustwireframe.frag"
    "shaders/robustwireframe.geom"
    "shaders/robustwireframe.vert"
)

qt_add_resources(wireframe "wireframe"
    PREFIX
        "/"
    FILES
        ${wireframe_resource_files}
)

set(obj_resource_files
    "../exampleresources/assets/obj/ball.obj"
    "../exampleresources/assets/obj/material-sphere.obj"
    "../exampleresources/assets/obj/plane-10x10.obj"
    "../exampleresources/assets/obj/toyplane.obj"
    "../exampleresources/assets/obj/trefoil.obj"
)

qt_add_resources(wireframe "obj"
    PREFIX
        "/"
    BASE
        "../exampleresources"
    FILES
        ${obj_resource_files}
)

install(TARGETS wireframe
    RUNTIME DESTINATION "${INSTALL_EXAMPLEDIR}"
    BUNDLE DESTINATION "${INSTALL_EXAMPLEDIR}"
    LIBRARY DESTINATION "${INSTALL_EXAMPLEDIR}"
)
