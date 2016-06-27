First use setup instructions:

Install Southpaw TACTIC v 4.4 v04
Create empty project from a project template (lies here:\project_templates\cgshort.zip), or you can make your own template template, using tactic web interface.
Install python 2.7 and pyside, and run main_standalone.pyw. Fill right variables in config window.
Or run from maya, copy paste all from main_maya.py, or use it as hotkey(instructions inside)
Create assets and have fun!

P.S. Everything is buggy
If you see any bug or have suggestions or feature request feel free to write to me.

Step by step:
You need Linux, or Windows.
Download Tactic 4.4 v04 Team or WM or Enterprise.
Install tactic on your system, d:/tactic for example (on Windows).
Tactic will set environment variables in your system: TACTIC_INSTALL_DIR and TACTIC_DATA_DIR. If not, you need to create them by yourself (go to Google and see how you can create env. vars) Add install dir to TACTIC_INSTALL_DIR (for tactic team) and data dir in TACTIC_DATA_DIR.
Download Python 2.7, and PIP and do "pip install PySide".
Download TACTIC Handler last version from Github.
Copy files to whatever directory you want. 
Open TACTIC Team folder and run TACTIC Server.bat. It will run and create initial sqlite db, and update it. 
Now you can browse TACTIC from your browser http://127.0.0.1:9123. So the TACTIC Handler by default try to connect to this address. If you Have Enterprise or WM version of TACTIC you need to change server address in the TACTIC Handler cofig.

Navigate to you TACTIC Handler dir and try run main_standalone.pyw. Probably you will see some Message and welcoming to go in Configuration, click it.
What's next you can see in video:
[YouTube](www.youtube.com/watch?v=z6sDVUhGNbI)