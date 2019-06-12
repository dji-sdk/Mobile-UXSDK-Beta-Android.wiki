Many applications that control DJI products using the DJI Mobile SDK share similar core functionalities. They will typically:
* Show a live view of the camera feed.
* Show product state (aircraft telemetry, battery level, signal strength, etc.).
* Allow the user to review and change product settings.
* Have basic functionalities such as automatic take off, land, go home.
To make an application, a developer typically has to provide this set of core functionalities before adding some unique ones.

The DJI UX SDK provides UI elements that have these core functionalities, and hence can be used to speed up development time. Developers can pick and choose which parts of the UX SDK they want to include, exclude and customize. 

With the UX SDK 5 Beta 1 version we are introducing an easy way to customize all the UI elements, as well as extend the base classes to build your own custom widgets. You can see the [UX SDK 5.0 Overview](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/UX-SDK-5.0-Overview) to understand the basic concepts used to build the UX SDK and follow the [Sample App Tutorial](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Sample-Application-Tutorial) to get started with the sample code provided.

The following widgets have been released as a part of the UX SDK version 5 Beta 1 - 
* [Altitude Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Altitude-Widget)
* [Compass Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Compass-Widget)
* [Dashboard Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Dashboard-Widget)
* [Distance Home Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Distance-Home-Widget)
* [Distance RC Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Distance-RC-Widget)
* [Horizontal Velocity Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Horizontal-Velocity-Widget)
* [Map Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Map-Widget)
* [Pre-Flight Status Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Pre-Flight-Status-Widget)
* [Remote Control Signal Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Remote-Control-Signal-Widget)
* [Simulator Control Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Simulator-Control-Widget)
* [Simulator Indicator Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Simulator-Indicator-Widget)
* [User Account Login Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/User-Account-Login-Widget)
* [Vertical Velocity Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Vertical-Velocity-Widget)
* [Vision Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/Vision-Widget)
* [VPS Widget](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/VPS-Widget)

You can use these alongside [UX SDK v4.10](https://developer.dji.com/ux-sdk/) to mix and match APIs and use widgets not currently available in the beta.

As always, the DJI Dev Team is committed to improving your developer experience. Please follow our guidelines on the [How to Contribute](https://github.com/dji-sdk/Mobile-UXSDK-Beta-Android/wiki/How-to-Contribute) page on our wiki for filling out any bugs or feature requests, or contributing to the code base. If you have any other questions, please send an email to dev@dji.com. We recommend frequently checking this repository for changes and new releases. 