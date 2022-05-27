## Prerequisites

- Your machine must have Eclipse Mosquitto installed. Follow the installation process [here](https://mosquitto.org/download/ "Installation guide for Eclipse Mosquitto MQTT Broker") if you don't have it installed.
- Your machine must have SMCE Godot installed. Follow the installation process [here](https://github.com/ItJustWorksTM/smce-gd/wiki "Installation guide for SMCE-gd by ItJustWorksTM") if you don't have it installed.
- Your machine must be able to run Java 11 programmes. Install Java 11 [here](https://www.oracle.com/java/technologies/downloads/#java11-windows "Installation for Java 11") if you don't have if you don't have it installed, scroll down on that site to find Java 11.
- Your machine must be able to run Maven projects. [Here's](https://www.jetbrains.com/idea/ "IntelliJ Idea IDE") a recommendation if you don't have an IDE to run it.
- Your machine must be able to generate Android Package files (APK). Install Android Studio [here](https://developer.android.com/studio "Installation for Android Studio") if you don't have it installed.
- You must have an Android device running Android 10 or later.


## Installation and setup

Before starting, make sure that hidden objects are shown in your file explorer.

For Windows: in file explorer, go to `Show` and tick the `Hidden objects` box.

For MacOS: press `Shift` + `Command` + `.` in the folder to show hidden objects (action might need to be repeated on occasion).


1. Download and unzip TankBattle.zip file from [releases](https://github.com/DIT113-V22/group-03/releases).
Drag `export_moon_crater.pkg` to 
(Windows) `C:/Users/<USERNAME>/AppData/Roaming/Godot/app_userdata/SMCE/mods`
(macOS) `Macintosh HD/Users/<USERNAME>/Library/Application Support/Godot/app_userdata/SMCE/mods`


2. Add/edit Mosquitto configuration file.

    1. (Windows) Run Notepad as administrator and add the following in the file: 
        ```
        listener 1883 <YOUR IPv4>
        allow_anonymous true
        ```
        Make sure to insert your IPv4 address. Save as `.config` in the same folder as the mosquitto executable.

    2. (MacOS) navigate to `Macintosh HD/usr/local/etc/mosquitto` or `Macintosh HD/opt/homebrew/Cellar/mosquitto/<MOSQUITTO_VERSION (e.g., 2.0.14)>/etc/mosquitto` (MacOS M1)

        Add the following lines to `mosquitto.conf`
        ```
        listener 1883 <YOUR IPv4>
        allow_anonymous true
        ```
       Save the changes to the file.


3. Run the MQTT broker.

    1. (Windows) Run cmd.exe in the same folder as the mosquitto executable and run the following command: `mosquitto -c .config`

    2. (MacOS and MacOS M1) open terminal and run the following command: `brew services start mosquitto`


4. Locate TankBattle/arduino/tank/tank.ino, line 19, and replace the value of mqttBrokerUrl with your IPv4 address.

5. Launch a Java IDE of your choice and locate `TankBattle/java-server/src/main/java/Utils.java`, line 8, and replace `“localhost”` with your IPv4 address.

6. Launch Android Studio and locate `TankBattle/android-app/app/src/main/java/org/dit113group3/androidapp/MainActivity.kt`, line 47, and replace the value of `LOCALHOST` with your IPv4 address.

7. In Android Studio, build an Android Package (APK) and export it to every player’s Android device. You can disregard any errors that Android Studio may highlight, the application will build just fine.

8. Run the Android Package on your Android device(s) to install the TankBattle app.

9. In your Java IDE, run `Main.main`.

10. Launch SMCE Godot and pick either Start Fresh or a saved profile.

11. In SMCE, go to Menu > World and pick `moon_crater/Moon_crater`.

12. In SMCE, add the desired amount of sketches. One sketch per player. Make sure that you select the included tank.ino sketch. Once added, compile the sketch.

13. Start as many tanks as players in SMCE. Double check that each tank has received a token, which can be done either through each tank's `Serial` or through your IDE's console.

14. Launch the TankBattle Android app and select play on all the players’ devices.


## Losing connection

The Java desktop app may lose connection to the MQTT broker at any point in time. If that is the case, follow these steps:


1. Re-run the Java application.

2. Re-run all the tanks.

3. Re-run all instances of the TankBattle Android application.
