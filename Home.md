# Design decisions

## Key principles

The following key principles defines the Seabass architecture:
* Seabass should provide as good UX as possible
* Seabass is a cross platform project. Currently planned target platforms:  
   * Sailfish OS
   * Ubports
* Maintenance should be as simple as possible.
* Build/testing should be as automated as possible.

## Architecture

The key principles principles results in the following decisions.  
The application consists of two components:
* Platform-specific GUI
   The platform-specific application provides native UI.  
   For the current target platforms it is a pure QML application with `pyotherside` being used when QML is not enough.
* Platform-agnostic editor engine  
   HTML5 application for the webView (the editor itself).
   
Hence all the core functionality is contained in a platform-independend web application.

UI and Editor interact using message-based (Pub/Sub-like) API.
Message flow implementations may vary across supported platforms:
* `runJavaScript` and `framescript:action` for Sailfish OS
* websockets for Ubuntu Touch

The message-based API is the only way of interaction between UI and the editor.
The editor is completely separated from the API, so both could be swapped with different implementations if needed.

The only critical requirement for a target platform is a WebView component that could handle HTML5 code editor.

## Directory structure

* `editor` - HTML5 Editor
* `generic` - platform-independent components that can be used within native applications across different platforms  
   * `py-backend` - pytotherside code, used to interact with the OS when QML is not enough.  
   * `qml` - common QML components, contains Editor API implementation
* `harbour-seabass` - Sailfish OS application
* `ubports-seabass` - UBports application

`/harbour-seabass/qml/generic` and `ubports-seabass/qml/generic` are links to `generic/qml` directory.