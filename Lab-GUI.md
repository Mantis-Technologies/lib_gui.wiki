# Table of Contents
* [Home](https://github.com/Mantis-Technologies/lib_gui/wiki)
* [Short Description](#short-description)
* [Long Description](#long-description)
* [Usage](#usage)
* [Design Choices](#design-choices)

# Short Description
The purpose of this class is to provide an a GUI interface to allow lab technicians at MCR Labs to be able to scan samples

# Long Description
* [Table of contents](#table-of-contents)

See the [long description of the GUI](https://github.com/Mantis-Technologies/lib_gui/wiki/GUI#long-description).

This GUI is merely a subclass of the GUI. There are a few minor differences for MCR Labs to speed up the process.

* The order_id on the order page is changed to sample_id
* The confirmation page is removed, as is the results page. The start page moves straight to the order page, and once the scan is complete you are moved again back to the order page.
* The prep_combo_box is shown. This allows an MCR lab technician to pick how the sample was formed (typically: Ground by hand, mechanically ground, intact flower).

# Usage
* [Table of contents](#table-of-contents)

## From the command line:

#### Shortcuts:
* Press q to kill the application
* Press n to advance to the next screen if you are in debug mode

Defaults:
```lib_gui --lab```

With debug mode on:
```lib_gui --lab --debug```

## From a script:

Defaults:
```python
from lib_gui import LabGUI
LabGUI().run()
```

With debug mode on:
```python
from lib_gui import LabGUI
LabGUI(debug=True).run()
```


# Design Choices
* [Table of contents](#table-of-contents)
* Preparation combo box is shown since Labs has many ways of preparing a sample, whereas the normal user for the GUI will always grind by hand.
* Notes are also shown, just in case we need to record something about a sample
* Pages are removed to increase speed
* See [Design Choices for the normal GUI](https://github.com/Mantis-Technologies/lib_gui/wiki/GUI#design-choices)