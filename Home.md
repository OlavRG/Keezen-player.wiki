Welcome to the Keezen-player wiki!

To play:
* Download code
* Open a Command Line Interpreter (cmd in Windows) in the root of the code
* In the CLI, activate the virtual environment with `.\venv\Scripts\activate`
* The following steps take place in the venv:
  * Download and install pyinstaller `pip install PyInstaller`
  * Now make .exe files from client.py and server.py: `python -m PyInstaller your_script.py`. Note the caps on _PyInstaller_.
    * If the created .exe immediately closes (due to an unknown error), type `cmd /K "C:\Path\To\App.exe"` in the command prompt to see the error
* Make sure all players are connected to the same network (or use a virtual network like Hamachi)
* One player starts dist\server\server.exe
* All players start dist\client\client.exe and connect to the IP of server.exe
* Enjoy!