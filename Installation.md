[Home](https://github.com/Mantis-Technologies/lib_raspi/wiki)

NOTE: The install for pyqt5 is incredibly weird and terribly broken. If you have pyqt5 pip installed at all, this will simply not work. Make sure to uninstall it from everywhere. Then you must apt install it. Even still, if you are in a virtual environment, this will not work. Even if you copy the files from the default python installation to your virtual environment, still it will not work because it is missing dependencies from the sip module from PyQt5. I have no idea why this is so unreasonably broken. It is not a raspberry pi issue, it also persists on Ubuntu. To avoid dealing with a litany of issues and having to develop an incredibly installation script, you cannot use a virtual environment. RIP.

If you ever want to create an automated install script that will install to a virtual environment:
https://askubuntu.com/a/690579/785421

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