## Document changelog
* 2016-04-28 : Creation
* 2016-05-05 : Added introduction, setup process 
* 2016-06-18 : Added two additional steps to setup process
* 2016-08-03 : Added instruction on how to configure automatic startup and shutdown using a Intel NUC computer and windows. 


# Introduction
This document is meant for administrators for the CScreens. In order to fully grasp all the details some technical knownledge is required. The target platform for the web app is Chrome running on Windows 10 (2016-05-07). It is possible to run the web app on other platforms such as Firefox on Linux (Ubuntu) but this is not tested and not guaranteed to work.

# Glossary
- CORS extension
In order for the web app to work we need to enable [*cross-domain resource sharing*](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing). This can by done by a extension to Chrome but if the Chrome is started from our script this is not necessary.


# Setup process

## Hardware
In order to wallmount the display you will require a VESA mount that. Other than that there are not any specific requirements on the hardware.

### Hardware Stack
- Display: Elo 3243L from Elo TouchSystem, 32" touch display ([user manual](http://media.elotouch.com/pdfs/manuals/SW601960.pdf))
- VESA mount for the display.
- Computer: Anything capable of running Windows 10 and provided a DVI cable to the display will suffice, [example](https://www.inet.se/produkt/1450050/intel-nuc-i5-6260u-skylake-2-5/#specs). Note that the RAM, harddrive and operating system will need to be purchased separately.
- Ethernet cable/WiFi enabled device: Recommended is using with a ethernet cable to provided stable internet access.

## Software
Every 5 minutes the web app will reload the page and navigate to the Home tab. If the hardware loses internet access it will thus show a empty page and will need to be reloaded manually. 

### Setup Process
1. Make sure to update Windows 10 to it latest release. Then go to [here](http://www.elotouch.com/Support/Downloads/Driver/DriverDownload/Default.aspx) and install the latest drivers for the display. Follow the instructions on Elotouch.com in order to install the drivers.

2. Set windows taskbar to auto-hide. Right click on the taskbar, select properties and uncheck "auto-hide the taskbar".

3. Disable touch screen feedback. Go to Control Panel, select Pen and Touch and uncheck "Show visual feedback when touching the screen".

4. In order to disable right-clicking, go to the Control Panel, select Pen and Touch, select press and hold under touch action, click on settings, uncheck "enable press and hold for right-clicking".

5. Locate the startup script in the repository (/scripts/windows/startup.bat) and run it by double clicking or right-clicking (Run as Administrator). This script will start Chrome in fullscreen mode with the client's [URL](http://project-handbook.github.io/interactive-screens/). The web app will by default open up the setup if this is the first time you run the web app, if it should fail all you need to do is append the string 'setup' to the end of the URL. By this point you should be looking at the setup page.
![Setup Process]()

6. Fill in the information relevant. 
All fields are explained in more detail below, note that the order might not be corresponding to the web app.
   * Title of the screen: This is the text at the top of the screen. 
   * Position of the screen: This map view displays the KTH main campus on Valhallavägen. In order to know where the screen is in the building and campus you will need to provided it's coordinates. This is done by clicking on the position on the map. The coordinates will be displayed below for manual manipulation. 
   * Choose school: Sets the school in which to look for departments in the selector below.
   * Default department: Selection here will show all the people working in the department when clicking the People tab. 
   * Address: This is the nearest street address of the screen.
   * Postal code: Self-explanatory.
   * City: Self-explanatory.
   * Telephone number: This will be the number be displayed to the visitors in the sidebar to the right.
   * Telephone number for deliveries: This will be the number displayed to the visitors in the sidebar to the right. The     telehpone number given here should be to which all the delivery mans should be calling when searching for someone.
   * Nearby Departments: Here you will add the nearby departments name for example 'HR', 'Finance', after entering the name of the department click 'Add' and this will add the department's name to the list shown under 'Nearest department'.
   * Nearest department: Here you will select the department to which this screen belongs to. It will be displayed in the sidebar to the right in bold together with the other ones in the list. In order to remove a department's name from the list click the 'Remove' button to the right. 
   * Opening hours: In some places the screens might want to show the opening hours of nearest department. 
   * Show opening hours?: The opening hours can be enable and disable with this checkbox. If this is enabled it will show a opening hour and closing hour textbox for each day of the week. 
   * Closed: If this checkbox is enabled no opening hours will be displayed for the day it will simply state 'Closed' on that day specified.

7. At the bottom of the page is two button; 'Load' and 'Save'. 
   * Save takes all the information in all of the fields and safes them. After hitting this button the web app will navigate to the Home tab. If you ever want to go back to the setup append the string '/setup' to the URL in the url bar of the browser.
   * Load takes all the previous information you might have entered at a previous setup and populates all the fields. This is how you would edit information on the screen. 

### Automatic shutdown and startup of computer running windows
#Shutdown
1. Open task scheduler in windows.
2. Click on **Create Task...** under the **Actions** menu located on the left hand side in the task scheduler.
3. Under the **General** tab , enter a name for the task to be created (e.g. "Daily Shutdown") and optionally a description of the task. Choose the **Run whether user is logged in or not** option and make sure the checkbox for **Run with highest privileges** is checked.
4. Under the **Triggers** tab, click on the **New..** button. Select the "Daily" radio button and choose a date and time that you wish the scheduled task shall be triggered for the first time (the task will then be triggered daily after the start date). 
5. Under the **Actions** tab, click on **New..**. Under "Program/script" enter **C:\Windows\System32\shutdown.exe** or locate the shutdown executable using the browse button. In the **Add arguments(optional)** field enter "-s -t 00".The **Start in(optional)** field shall be left blank.
6. Under **Conditions** menu check the "Wake the computer to run this task" checkbox. All other checkboxes in this menu shall be unchecked.
7. Click **Ok** button

Automatic shutdown is now configured and will be executed daily, every day until the created task is disabled by the user. 

#Startup 

Automatic startup is configured in the bios of the computer and not in windows. 

1. Start the computer and as soon as the first logo screen appears press F2. This can not be done with a bluetooth keyboard, but requires a wired keyboard connected with a USB port. 
2. In the startup view press the advanced button in the bios interface and go to the power menu.
3. Check the box for **Wake System from S5**.
   * **Wakeup Date** shall be set to 0 which means that the automatic startup will occur daily.
   * **Wakeup Hour** select wakeup hour (24h-format).
   * **Wakeup Minute** select wakeup minute. 
   * **Wakeup Second** select wakeup second. 
4. Press the exit and save button (F10).

#Autostart of web application.

To start the web application automatically on startup, follow the following steps.

1. To open the autostart folder start the windows command prompt, enter **shell:startup** and hit enter.
2. Copy the **startup.bat** file (that can be found in the scripts folder in this github repository) to the startup folder. 

The **startup.bat** script will now be executed automatically on startup.   


#### Software Stack
- Windows 10
- Chrome 

# Hosting 
Since the client is a web application it needs to have a server in order to deliver the HTML, CSS and Javascript to the clients. At this point in time the hosting provider is Github Pages which is a free static hosting provider for Github repository projects. Any host that supports providing static web resources, a majority of hosts do, will be suitable host for the web application.