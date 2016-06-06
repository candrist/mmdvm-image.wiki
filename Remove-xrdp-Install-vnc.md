1. Remove xrdp
  - sudo apt-get remove xrdp && && sudo apt-get -y autoremove && sudo apt-get -y autoclean

2. Install vnc
  - https://www.raspberrypi.org/documentation/remote-access/vnc/
  - It is important add at the end of .vnc/xstartup :  startxfce4 &