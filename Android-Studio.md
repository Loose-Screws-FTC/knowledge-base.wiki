# Android Studio

## Installing Android Studio
[Download Link](https://developer.android.com/studio)
Download and run the appropriate installer for your platform.

While running the installer, make sure to install the Android SDK and Java JDK as requested.

Once the project is successfully open, you need to accept the Android licenses. Locate the Android SDK command line tools path, and in the proper directory, run the command "sdkmanager --licenses", then accept all the licenses.

## Building the project
With the project open in Android Studio, you now need to connect the program to the Robot Controller. You can connect via USB or wirelessly. It's easier to do it wirelessly, using the "ADB Wi-Fi" plugin for Android Studio (find plugins via Settings -> Plugins). With the plug-in's tab open, click the "+" icon, and enter 192.168.43.1:5555 for the IP and port, while connected to the Robot Controller's wi-fi network.

Now, you have to ensure that the correct build target is selected in Android Studio, and have it build the app to the device. Make sure to pull from the Git repository before building the app, to avoid any conflicts with team members.