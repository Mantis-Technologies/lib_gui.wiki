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

The user interface is located in the [gui.ui](https://github.com/Mantis-Technologies/lib_gui/blob/master/lib_gui/gui.ui) file. This can be edited using the [PyQt5 designer](https://pypi.org/project/PyQt5Designer/)

Along the rail that the motor moves along, there are several pin ins that serve as reference points. When the motor is moving, as it passes these pin ins, we will know where the motor is. The purpose of this class is to provide an API to move the motor to any reference pin point. It inherits from the [Motor](https://github.com/Mantis-Technologies/lib_raspi/wiki/Motor) class.

There are two main functions in this class. The first is called upon initialization, and determine the pin positions. The determine_pin_positions function works as follows:
1. calls the _init_position function to move to the home reference pin (closest to the motor)
    * This calls the _reach_home_position func to move to home pin until either the home_position_pin_in is set to high, or the ticks_until_error is reached (upon which it errors)
        * After reaching this point, the current_position is set to 0
    * Then the _reach_home_position function is called again, but with slower speed to be more precise
2. the _fill_pin_positions_dict function is called. This fills a dictionary of the format pin: {start: (int), end: (int)}. The postions in this functions are just ticks of the stepper motor.
    * Direction is set to be farther from the motor
    * Until positions dict is filled or an error occurs:
        * A tick is performed in the direction away from the motor
        * If any reference pins are high, add to the start and end of their positions
3. Move to the sample scan (optional) to speed up initial scan

The other main function in this class is the move_to_pin function. This moves so that the arbitrary reference pin in becomes high. The move_to_pin function works as follows:

1. Move to the position of the reference pin. The position is the average of the start and end in the pin_positions dict. This calls the [Motor]https://github.com/Mantis-Technologies/lib_raspi/wiki/Motor) move_to_position function.
2. If the reference pin is not high, then the calibration must be off. The pin positions are determined, and the function is called again (only once)


# Usage
* [Table of contents](#table-of-contents)

NOTE: WHILE RUNNING - MAKE SURE TO halt other heavy processes. This is because the Raspberry Pi is not a real time system, and if other processes halt the python process then the stepper motor will not remain smooth and can cause clicking.

NOTE: Always use the context manager, or call the close function upon finishing. This will preserve the board.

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