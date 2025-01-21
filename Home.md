Welcome to the Keezen-player wiki!

To play:
* Download code
* Download and install pyinstaller (cmd: pip install PyInstaller)
* Now make .exe files from client.py and server.py (cmd: python -m PyInstaller your_script.py. Note the caps on _PyInstaller_.
  * If the created .exe immediately closes (due to an unknown error), type the following in the command prompt to see the error:
  > _cmd /K "C:\Path\To\App.exe"_ 
* Make sure all players are connected to the same network (or use a virtual network like Hamachi)
* One player starts dist\server\server.exe
* All players start dist\client\client.exe and connect to the IP of server.exe
* Enjoy!