## Document changelog
* 2016-04-28 : Creation
* 2016-05-05 : Added introduction, setup process 

### TODO List
- Disable right-clicking in Windows 10
- Techinical dependencies?
- NUC setup?
- Screen setup?
- ...

# Introduction
This document is meant for administrators for the CScreens. In order to fully grasp all the details some technical knownledge is required. 
The first section is about the process of setting  up a new screen in a new location.

# Glossary
- CORS extension
In order for the web app to work we need to enable [*cross-domain resource sharing*](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing). This can by done by a extension to Chrome but if the Chrome is started from our script this is not necessary.


# Setup Process
Locate the startup script (*START UP SCRIPT NAME HERE*) and run it by double clicking or right-clicking (Run as Administrator). This script will start Chrome in fullscreen mode with the client's [URL](http://project-handbook.github.io/interactive-screens/). The web app will by default open upp the setup if this is the first time you run the web app, if it should fail all you need to do is append the string 'setup' to the end of the URL. By this point you should be looking at the setup page.
![Setup Process]()

## 