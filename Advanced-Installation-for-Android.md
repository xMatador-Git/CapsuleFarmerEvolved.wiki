# CapsuleFarmerEvolved for Android

## Prerequisite:
- Android 7.0 or newer.
- Latest Termux from F-droid (version 0.118.0): [F-droid](https://f-droid.org/en/packages/com.termux/)/[direct APK download](https://f-droid.org/repo/com.termux_118.apk)

## Installation:
1. Open Termux.
2. Run `pkg update && pkg upgrade`
skip all the steps by pressing **enter/N** when asked.
3. Install python, git and pipenv (press Y when asked):
`pkg install python && pkg install git && pip install pipenv`
4. Clone this repo:
`git clone https://github.com/LeagueOfPoro/CapsuleFarmerEvolved`
5. Move to the directory:
`cd CapsuleFarmerEvolved`
6. Install the Python virtual environment:
`pipenv install --python /data/data/com.termux/files/usr/bin/python`
7. Edit the configuration file: `nano config.yaml`
- Use arrow keys to move the cursor.
- Edit your username and password.
- When finished click **Ctrl + O** then enter to save.
- **Ctrl + X** to exit.
8. Run the tool: 
a. Normal method: `pipenv run python ./main.py`
Or b. Using **restarter.sh** for automatic restart:
- Install wget first: `pkg install wget`
- Then get the automatic restart script:
`wget https://raw.githubusercontent.com/xMatador-Git/CapsuleFarmerEvolvedRestartScript/main/restarter.sh`
- Run the program using `bash restarter.sh`
- If the program outputs a syntax/ command not found error, use 
`sed -i 's/\r$//' restarter.sh` and rerun the program.
9. Go to status bar notifications, find Termux, press “**_Acquire wakelock_**”, which lets Termux run always so the program doesn’t get killed in the background.

Guide written by _candsad#0337_ and _Pengarrow#8873_ tested on Termux 0.118.0 with Android 11 and 13.

Thanks to _Matador#2997_ for providing the restarter.sh method.