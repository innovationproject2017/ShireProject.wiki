Welcome to the ShireProject wiki!

Installations required if you are working on code:
1) Arduino IDE
2) XLR8, Adafruit nRF51, Adafruit Neopixel and XLR8 Neopixel libraries
> For XLR8 library installation follow steps on: http://www.aloriumtech.com/xlr8-quickstart/

> For Adafruit Neopixel installation: https://learn.adafruit.com/adafruit-neopixel-uberguide/arduino-library-installation

> For Adafruit Bluetooth LE nRF51: https://learn.adafruit.com/adafruit-bluefruit-le-shield/software

For easy access to Git repository:
You can use GUI/webpage or command line. 

To Use GitHub Desktop, follow these steps:
1) Clone the Repository

1.1) Go to https://desktop.github.com/ and download the desktop app (may need to go to Employee Hotspot Wifi)

1.2) Sign into GitHub Account

1.3) Go to File -> Clone Repository (This will bring up a pop window)

1.4) Go to the URL tab, copy this URL (https://github.com/innovationproject2017/ShireProject) into the URL text box, and leave the local path as the default (take note of the local path for future reference)
 
1.5) Click the "Clone" button to clone the project to your local machine

2) Creating a branch

2.1) Make sure you have the Shire Project as the current repository selected on the left side of the main page of GitHub Desktop App

2.2) Selecting the current branch section on the main page

2.3) In the filter textbox, type a name for the branch you want to create (preferably one similar to your git username or windows username)

2.4) All done!


To Use Command Line, follow these steps:
1) Download Git from: https://git-scm.com/downloads
2) Using command prompt - change the configuration following instructions on: https://help.github.com/articles/setting-your-username-in-git/
> Change it to your Git username and email
3) To clone the repository, type: 
> git clone https://github.com/innovationproject2017/ShireProject.git
4) You are not on the master branch, to check the branches that exist, type:
> git branch
5) If your branch does not exist - Checkout your own branch by typing:
> git checkout -b <your_branch_name(preferably your last name)>
If your branch exists, to switch to it type:
> git checkout <your_branch_name>
6) To push your work to the repository, type:
> git add <file/directory_name>

> git commit -m "short message with listing changes made"

> git push origin <your_branch_name>

Code:
1) To begin with, understand some of the example codes that come with the XLR8, Bluetooth LE shield and Neopixel libraries, to open these example codes:
> Open Arduino IDE

> Click on File -> Examples

> <device_name(eg: Adafruit BluetoothLE nRF51)> -> example code 

2) To control the neopixel using Bluetooth:
> Download code located at the end of this page: https://learn.adafruit.com/adafruit-bluefruit-le-shield/controller

> Change the code: Update the NUM_PIXELS to the number of neopixels you are using

> Download the "Bluefruit LE" app on your phone

> Program XLR8 with code

> Open the app, look for the Adafruit LE shield and connect to it as a "controller"

> Use the "color picker" to send different colors or "control pad" to send different patterns to the neopixel strand 
 
Few tips:
1) Raise issues with correct label(help wanted,bug etc).
2) Add comments on an issue in case you discover information that might help solving that issue.
3) If you are done with your issue, close that issue and check the Issues page to take up new ones/help with an existing ones.
4) Add new pages/info to this wiki!
