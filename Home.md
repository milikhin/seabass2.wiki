# Workarounds and Design decisions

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
The application consists of two components (to provide great UX and cross platform availability the same time):
* Platform-specific GUI
   The platform-specific application provides native UI.  
   For the current target platforms it is a pure QML application (to keep things simple) with `pyotherside` being used when QML is not enough.
* Platform-agnostic editor engine  
   HTML5 application for the webView provides business logic (the editor itself).
   
Hence all the core functionality is contained in a platform-independend web application.
To keep things simple Seabass relies heavily on upstream code editor component with as few modifications as possible.

UI Application and Editor interacts using message-based (Pub/Sub-like) API.
Message flow implementations may vary across supported platforms:
* `navigation.qt.postMessage` supported by QtWebKit 3.0 is used for Sailfish OS
* `runJavaScript` and `onNavigationRequested` supported by WebEngineView are used for UBports

The message-based API is the only way of interaction between UI and the editor.
The editor is completely separated from the API, so it can be swapped with another one (like codemirror-next for example) if needed.

The only critical requirement for a target platform is a WebView component that could handle HTML5 code editor.

## Directory structure

* `editor` - HTML5 Editor
* `generic` - platform-independent components that can be used within native applications across different platforms  
   * `py-backend` - pytotherside code, used to interact with the OS when QML is not enough, to list directory's content for example. Currently used by `ubports-seabass` app.  
   * `qml` - common QML components, contains Editor API implementation
* `harbour-seabass` - Sailfish OS application
* `ubports-seabass` - UBports application

`/harbour-seabass/qml/generic` and `ubports-seabass/qml/generic` are links to `generic/qml` directory.