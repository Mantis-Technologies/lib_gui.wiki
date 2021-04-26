# Table of Contents
* [Home](https://github.com/Mantis-Technologies/lib_gui/wiki)
* [Short Description](#short-description)
* [Long Description](#long-description)
* [Usage](#usage)
* [Design Choices](#design-choices)
* [Hardware](#hardware)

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

```python
from lib_raspi import Rail
with Rail() as rail:
    # To move to a pin
    rail.move_to_pin("home_position_pin_in")
    # To do a continuous scan (this function is a generator)
    # pin to start scan at, mm to scan left and right
    for position in rail.continuous_scan("sample_scan_pin_in", 4):
        # Take scan here
        pass
```

NOTE: for a list of pins, see [MotorBoard](https://github.com/Mantis-Technologies/lib_raspi/blob/master/lib_raspi/rail_api/motor_board.py)

# Design Choices
* [Table of contents](#table-of-contents)
* Over time the motor may slip, so upon failure to reach any pin position the determine_pin_positions will occur again, and the function will be called again
* Continuous scan is used to move across the sample as you are scanning it. This is because the samples are not uniform, and are ground by a user. The variance in the samples are high, depending on which side of the plants are facing the sun, etc.
* Positions in ticks are used instead of reference pins to allow for a general speeding up and slowing down using acceleration. This is why we don't just move to a reference pin but move to it's position.

# Hardware
* [Table of contents](#table-of-contents)
* Need docs for this
* The motor is a [TMC2209 stepper driver](https://www.trinamic.com/fileadmin/assets/Products/ICs_Documents/TMC2209_Datasheet_V103.pdf)