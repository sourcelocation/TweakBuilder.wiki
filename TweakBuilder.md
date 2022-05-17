# How does it work?
* The UI is mostly made using SwiftUI and Storyboard, but only in the necessary parts. 
* Layout is made using TBLayoutExporter, that is a one-time program, that runs on the device and exports a selected view and it's child views to a Layout JSON (also removes duplicated objects, ex. App Icons on StoryBoard).
* Headers are needed for TweakBuilder to know what functions and variable each class has.

Here's a visualization:
![Untitled Diagram drawio](https://user-images.githubusercontent.com/52459150/168876190-606cb86e-7bc4-480b-aad0-9ca2f9a3eab2.png)