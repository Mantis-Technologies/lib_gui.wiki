[Home](https://github.com/Mantis-Technologies/lib_raspi/wiki)

1. Fork it! (or if you are a contributor, clone it)
2. Create your feature branch: `git checkout -b my-new-feature`
3. Make your changes in the style of the structure.
    * Keyboard shortcuts go in actions.py.
    * A new page must be added to the enum in Page.py, with the value being the index of the page.
        * If other pages indexes are changed, these must be updated accordingly
    * Commands associated with that page must go in pages/my_page_name.py
    * Changes to the UI can be made in the pyqt5-designer in the gui.ui file
    * All pngs should be stored in the pngs folder
4. Make your code pep8 compliant
5. Document changes in [history](https://github.com/Mantis-Technologies/lib_gui/wiki/History)
6. Document changes in [wiki](https://github.com/Mantis-Technologies/lib_gui/wiki)
7. Make sure to run unit tests - all pull requests without testing will be rejected!
8. Commit your changes: `git commit -am 'Add some feature'`
9. Push to the branch: `git push origin my-new-feature`
10. Submit a pull request
11. If you are not on my team, email me at jfuruness@gmail.com