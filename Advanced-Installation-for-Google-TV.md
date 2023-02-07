# CapsuleFarmerEvolved for Google TV

## Prerequisite:
- Chomecast with [Google TV](https://i.imgur.com/XifsPg8.png)
- USB Type-C Hub (With Power Delivery passthrough)
- Keyboard and Mouse (Wireless preferred)
- Latest Termux APK from F-droid (version 0.118.0): [F-droid](https://f-droid.org/en/packages/com.termux/)/[direct APK download](https://f-droid.org/repo/com.termux_118.apk)

### ⚠️NOTE⚠️
It's recommended that you try to run the farmer on your phone first like a testing ground, before trying this installation on the Chromecast, with this guide: [CapsuleFarmerEvolved for Android](https://docs.google.com/document/d/1jUhTb7KF_LCO7I1-IMzlFQnNmsiV9GkivxpG-wDOFRI/edit)

## Preparations:
**(This part assumes you know how to download and sideloads apps on the Chromecast)**
1. On your phone download the Termux APK file.
2. Install on both your phone and Chromecast the [“Send Files to TV”](https://play.google.com/store/apps/details?id=com.yablio.sendfilestotv&hl=en&gl=US&pli=1) app.
3. Install any File Explorer on your Chromecast. [(Example)](https://play.google.com/store/apps/details?id=com.google.android.apps.nbu.files&hl=en_IN&gl=US)
4. Enable Dev Mode on the Chromecast to install APKs:
- Go to **Settings > System > About**
- Highlight “**Android TV OS Build**” and click it around 10 times until you see the message “You are now a Developer”
- Go back to **System** and you now will see the **Developer options**, go inside and see if the “Enable developer options” is enabled.
- With it enabled you can now install Unknown Sources APK files on your Chromecast.
5. Use the Send Files to TV app to send the Termux apk to your Chromecast, then use the File Explorer app of your choice to find the APK and install it, as any other android app.
- Additionally to make sure to keep Termux from being terminated, you can change the display uptime with:
**Settings > System > Power & Energy > Turn off display > Never**
6. Connect your Keyboard and Mouse to the USB Hub

### ⚠️NOTE⚠️

Due to the heavy modification of Android, and depending on your keyboard layout you may need to switch back and forth the keyboard and the android virtual keyboard to type some of the special characters for the commands.

## Installation:
1. Find and open Termux.
2. With your keyboard, run `pkg update && pkg upgrade`
skip all the steps by pressing enter/N when asked.
3. Install python, git, pipenv and wget (press Y when asked):
`pkg install python && pkg install git && pkg install wget && pip install pipenv`
4. Clone this repo:
`git clone https://github.com/LeagueOfPoro/CapsuleFarmerEvolved`
5. Move to the directory:
`cd CapsuleFarmerEvolved`
6. Install the Python virtual environment:
`pipenv install --python /data/data/com.termux/files/usr/bin/python`
7. Edit the configuration file: `nano config.yaml`
- Use arrow keys to move the cursor.
- Edit your username and password.
- When finished click Ctrl + O then enter to save.
- Ctrl + X to exit.
8. You should use this before running the farmer to keep it working, type `termux-wake-lock`, which lets Termux run always so the program doesn’t get killed in the background.
- With `termux-wake-unlock`  you undo the previous command in case needed.
9. Run the tool: 
a. Normal method: `pipenv run python ./main.py`
Or b. Using restarter.sh for automatic restart:
`wget https://raw.githubusercontent.com/xMatador-Git/CapsuleFarmerEvolvedRestartScript/main/restarter.sh`
Run the program using `bash `restarter.sh`
- If the program outputs a syntax/ command not found error, use 
`sed -i 's/\r$//' restarter.sh` and rerun the program.

- You can terminate the current Termix session right-clicking the terminal, and then “Kill Process”
- In case you want to terminate Termux running in the background you can do so:
**Settings > Apps > Termux > Force stop**

Original guide written by _candsad#0337_ and _Pengarrow#8873_ tested on Termux 0.118.0 with Android 11 and 13.
Thanks to _Matador#2997_ for providing the restarter.sh method.
Updated guide based on _candsad#0337_ one, for Google TV by _Maximo#5396_