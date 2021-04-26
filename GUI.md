# Table of Contents
* [Home](https://github.com/Mantis-Technologies/lib_gui/wiki)
* [Short Description](#short-description)
* [Long Description](#long-description)
* [Usage](#usage)
* [Design Choices](#design-choices)

# Short Description
The purpose of this class is to provide an a GUI interface to allow a user to test their sample

# Long Description
* [Table of contents](#table-of-contents)

This class creates a GUI using PyQt5 that allows a user to order and consequently test their sample.

The user interface is located in the [gui.ui](https://github.com/Mantis-Technologies/lib_gui/blob/master/lib_gui/gui.ui) file. This can be edited using the [PyQt5 designer](https://pypi.org/project/PyQt5Designer/).

This user interface is read into the GUI class located in the [gui.py](https://github.com/Mantis-Technologies/lib_gui/blob/master/lib_gui/gui.py) file.

The user interface mainly uses a stackedWidget, which allows for multiple pages to be loaded at once. To keep track of which page is which index, an enum of Page is used in the [page.py](https://github.com/Mantis-Technologies/lib_gui/blob/master/lib_gui/page.py) file, where you can see all possible pages.

The _switch_to_page function is integral to this class. It allows the switching between pages. PyQt5 is event driven. This means that if you have a callback to a function (for example, switch page and move rail to eject position), that callback will happen before the screen has changed. By calling the process events function in this method, we can avoid this issue.

All pngs for the gui are located in the [pngs](https://github.com/Mantis-Technologies/lib_gui/tree/master/lib_gui/pngs) directory

For each page, the associated functions with that page are located in the [pages](https://github.com/Mantis-Technologies/lib_gui/tree/master/lib_gui/pages) directory. This includes switching to that page, button clicking callbacks, etc. This is so that for the actual application, these methods can be easily inherited.

The actions/shortcuts are located in [actions.py](https://github.com/Mantis-Technologies/lib_gui/blob/master/lib_gui/actions.py). These are just keyboard shortcuts that can be called at anytime. Mainly, to close the gui you can type q. To move to the next page (if you are in debug mode) you can press n. This was to avoid being stuck at the loading screen (which has no way of moving forward unless this method was inherited).

The types of preparation for the sample are captured in [prep.py](https://github.com/Mantis-Technologies/lib_gui/blob/master/lib_gui/prep.py). For the normal GUI, all samples are ground by hand.

For the page order itself:

* Boot page: This is loaded by default. This is for when we have just booted and the system is calibrating
* Start page: This is loaded after boot completes. This contains a single button - begin. Pressing this brings you to the confirmation page.
* Confirmation page: The confirmation page is confirming whether or not a user is over 21. If yes, the user will move on to the order screen. If no, the user will move back to the start page
* Order page: The user enters their order number and moves onto the next page load sample page. If the user cancels, they move back to the start page.
* Load page: The user loads their sample. If they press finished loading, the scanning screen will load. If they press cancel, they will be moved back to the start.
* Scanning page: The screen that indicates scanning is occuring. Once this is complete, the results screen will load
* Results screen: This screen shows the results of the scan. Once the user presses complete, the user will be taken back to the start page
* Error: The error screen

# Usage
* [Table of contents](#table-of-contents)

## From the command line:

#### Shortcuts:
* Press q to kill the application
* Press n to advance to the next screen if you are in debug mode

Defaults:
```lib_gui --gui```

With debug mode on:
```lib_gui --gui --debug```

## From a script:

Defaults:
```python
from lib_gui import GUI
GUI().run()
```

With debug mode on:
```python
from lib_gui import GUI
GUI(debug=True).run()
```


# Design Choices
* [Table of contents](#table-of-contents)
* A separate GUI is used for MCR to save time. They do not need to see all the screens or press all the buttons, they just need to enter samples into our database
* When switching pages, the switch happens immediately rather than waiting for the entire callback stack to occur. This is to allow another application to inherit these methods to use them easier.
* A stackedWidget is used to prevent loading
* There is no screen to change the internal settings of the kiosk because this would increase the attack surface
* We allow a user to close the screen with q because they would not have any other way of closing the app since it is full screened
* In debug mode, the user can move to the next screen with n because some screens have no buttons to advance
* Each page has it's own file with functions to increase readability and make it incredibly easy to inherit and modify
* PyQt5 was used over Kivy and tkinter for several reasons. Tkinter looks terrible. Kivy looks better but it does not work well with the colors of our logo, and it is very hard to change even simple things. Even just rounded corners on Kivy is a pain to implement. Additionally, the initial GUI was already coded in PyQt5.