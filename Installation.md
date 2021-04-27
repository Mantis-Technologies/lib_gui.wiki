[Home](https://github.com/Mantis-Technologies/lib_raspi/wiki)

NOTE: The install for pyqt5 is incredibly weird and terribly broken. If you have pyqt5 pip installed at all, this will simply not work. Make sure to uninstall it from everywhere. Then you must apt install it. Even still, if you are in a virtual environment, this will not work. Even if you copy the files from the default python installation to your virtual environment, still it will not work because it is missing dependencies that you cannot install. I have no idea why this is so unreasonably broken. It is not a raspberry pi issue, it also persists on Ubuntu. Because of this, you cannot use a virtual environment. RIP.

2. To install

* for development:
```bash
git clone https://github.com/Mantis-Technologies/lib_gui.git
cd lib_gui
pip3 install wheel
sudo python3 setup.py develop
pip3 uninstall PyQt5
sudo apt-get remove -y python3-pyqt5
sudo apt-get install -y python3-pyqt5
```

3. Optional [testing](https://github.com/Mantis-Technologies/lib_gui/wiki/Testing).