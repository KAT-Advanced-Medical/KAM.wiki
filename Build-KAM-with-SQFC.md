# 1. Requirements
* Arma 3
* Arma 3 Tools (available on Steam)
* new P-drive
* Run Arma 3 and Arma 3 Tools directly from steam once to install registry entries (and again after every update)
* Windows (Mac or Linux isnt supported yet)
* [Python 3.x](https://www.python.org/)
* [ACE3](https://github.com/acemod/ACE3/tree/master) local clone of the reository
* [CBA](https://github.com/CBATeam/CBA_A3/tree/master) local clone of the reository
* [KAM](https://github.com/Tomcat-SG/KAM) local clone of the reository
* [HEMTT](https://github.com/BrettMayson/HEMTT)
* [ArmaScriptCompiler](https://github.com/dedmen/ArmaScriptCompiler)

# How to - Step by Step
1. Install [Python 3.x](https://www.python.org/). If you are not sure, if it is already installed, then you can check it in cmd using the command `python` or `py`. If it is installed, then it shows you the version of your python. Make sure you are running a 3.X version.
2. Make a folder, which should be your new P-Drive
3. Open A3Tools and register the path of your P-Drive (Path of the folder created in Step 2)
4. Mount the P-Drive
5. Extract Game Data (A3Tools -> Project Drive Management -> Extract Game Data -> Run). This may take a while. Pls wait until its done.
6. Clone the repository of ACE3, CBA and KAT
7. Copy the whole KAT Repo to your P-Drive
8. Run the setup.py from ACE3 Repo
9. Run the setup.py from the CBA Repo
10. Run the setup.py from the KAT Repo
11. Install HEMTT (Download the latest version/zip from github and double click the setup.exe)
12. Download the latest ArmaScriptCompiler from github and copy the .exe file to your P-Drive and into the bin folder of your HEMTT installation
13. Run Powershell in the folder P:\x\kat
14. Use the command `hemtt build --release`. Now there should be a new folder in your P-Drive called releases. In there you can find the packed and signed .pbo files.
15. Check that everything worked fine. Open a random .pbo file and check the functions folder. If there are for every .sqf file also .sqfc files, then everything was done right.

* Sometimes it is needed for some commands to run cmd or powershell as admin. So if something doesnt work with the normal user, then try it as admin.

## Important/Useful Information
* hemtt pulls the version from `addons/main/script_version.hpp`
* `powershell -Command Remove-Item './addons/*' -Recurse -Include *.sqfc` can delete every .sqfc file in the addons folder. You need to run it everytime before you build a new release!

# Feedback
* This isn't a very professional tutorial. So you need some technical background to get it work. If there is anything we can optimize in this tutorial, then let us know on our [Discord](https://discord.gg/TDJyBmc)