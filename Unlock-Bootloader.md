The process of unlocking your bootloader is like any other Android device, and will wipe all data on your phone. Before we begin, you'll need ADB and fastboot. Both tools are provided in the [Android Platform Tools](https://developer.android.com/studio/releases/platform-tools). On Linux, ADB and fastboot are often their own packages that can easily be installed with your distributions native package manager. Additionally, on Linux, you'll also need to ensure you have proper [udev rules](https://github.com/M0Rf30/android-udev-rules) setup.

The first thing you'll want to do is enable 'Developer options' on your Duo. To do so, go to the 'About' tab in Settings and tap on the 'Build number' 5 times. Provide your password and then you should be good to go.

Now, enable 'OEM unlock' and 'USB debugging' in 'Developer options' on your device (Settings -> System -> Developer options).

From here, plug in your device to your computer. A prompt will appear on the device asking if you'd like to give access to the device over ADB to your computer. You must allow it to do so. If you accidentally do not, just toggle the 'USB debugging' option off then back on.

Things are very simple from this point on. Open a terminal and then run:

`adb reboot bootloader`

Give it a second, and once you notice your device is in the bootloader, run the final command:

`fastboot flashing unlock`

Use the volume keys to select the option to unlock the device and tap power to confirm.

You have now successfully unlocked your device!