[Home](https://github.com/Mantis-Technologies/lib_raspi/wiki)

NOTE: The install for pyqt5 is incredibly weird and terribly broken. If you have pyqt5 pip installed at all, this will simply not work. Make sure to uninstall it from everywhere. Then you must apt install it. Even still, if you are in a virtual environment, this will not work. You must copy the files from the default python installation to your virtual environment. I have no idea why this is so unreasonably broken. It is not a raspberry pi issue, it also persists on Ubuntu.

2. To install

After activating your python environment:

* for development:
```bash
git clone https://github.com/Mantis-Technologies/lib_gui.git
cd lib_gui
pip3 install wheel
python3 setup.py develop
pip3 uninstall PyQt5
sudo apt-get remove python3-pyqt5
sudo apt-get install -y python3-pyqt5
# Copy installation files from /usr/local/lib/python3.x/dist-packages/ to 
# env/lib/python3.x/site-packages/
```

3. Optional [testing](https://github.com/Mantis-Technologies/lib_gui/wiki/Testing).