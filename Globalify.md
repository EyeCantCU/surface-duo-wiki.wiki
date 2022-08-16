# Steps

1. Extract 'payload.bin' from the global Surface Duo recovery image.
2. Use payload_dumper from the rooting guide to extract the partition images.
3. Copy all the partition images to `/sdcard/duo` on the target Surface Duo.
4. Download [globalify.sh](https://github.com/EyeCantCU/surface-duo-wiki/blob/master/globalify/globalify.sh) and save it as `globalify.sh` on the root of the target Surface Duo.
5. Open a terminal with adb and run the following
   1. `adb shell`
   2. `su`
   3. `cd /data/local/tmp`
   4. `mv /sdcard/globalify.sh ./`
   5. `chmod +x globalify.sh && ./globalify.sh`
6. Exit adb shell and run `adb reboot recovery`. You might have to press Volume Up + Power to get past the "No Command" screen.
7. Pick the "sideload through adb" option.
8. Then run `adb sideload name_of_duo_global_ota.zip`. This might fail at 94-98%; but should still work. If not, just boot into recovery and retry from step 6.
9. Reboot.
10. Profit!!!!