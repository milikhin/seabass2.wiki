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
* Platform-specific application  
   The platform-specific application provides native UI and contains no business logic (editor itself).  
   For the current target platforms it is a pure QML application to keep things simple.
* Platform-agnostic editor engine  
   HTML5 application for the webView provides business logic (editor itself) and no UI.  
   Why HTML5? Because there are great ready to use web-editors available, that have no match among native QML components.
   
Hence all the core functionality is contained in a platform-independend web application.
To keep things simple Seabass relies heavily on upstream code editor component with as few modifications as possible.

UI Application and Editor interacts using message-based (Pub/Sub-like) API.
Message flow implementations may vary across supported platforms:
* `navigation.qt.postMessage` supported by QtWebKit 3.0 is used for Sailfish OS
* `runJavaScript` and `onNavigationRequested` supported by WebEngineView are used for UBports

The message-based API is the only way of interaction between UI and the editor.
The editor is completely separated from the API, so it can be swapped with another one if needed.

The only critical requirement for a target platform is a WebView component that could handle HTML5 code editor.

## Directory structure

* `editor` - HTML5 Editor
* `harbour-seabass` - Sailfish OS application  
* `ubports-seabass` - UBports application  

`/harbour-seabass/qml/generic` and `ubports-seabass/qml/generic` directories contain **exactly the same files**  -- QML code that is shared between the Sailfish OS and UBports applications (ideally these files should not be duplicated, but copied somehow from a single location as a build step).