If your device is running AOSP, you're looking at the wrong section. [Read this instead](/cachiusa/orangefox_device_xiaomi_veux/wiki/Installation-%E2%80%90-Type-I).

## Installation - boot
1. Backup the required partitions, using [this guide](/cachiusa/orangefox_device_xiaomi_veux/wiki/Backup)
2. Verify if the backup is working by flashing the images in fastboot
3. Make sure you have [JDK11+](https://www.oracle.com/java/technologies/downloads/#java17) and [Python3](https://www.python.org/downloads/).
4. Install the following packages
* Linux / WSL: `sudo apt install git device-tree-compiler lz4 xz-utils zlib1g-dev openjdk-17-jdk gcc g++ python3 python-is-python3 p7zip-full android-sdk-libsparse-utils erofs-utils`
* Mac: `brew install lz4 xz dtc`
* Windows: Install openssl and device-tree compiler with [chocolate](https://chocolatey.org/install)
`choco install openssl dtc-msys2 zip vim`
5. Download the image patcher

        git clone https://github.com/cfig/Android_boot_image_editor
        cd Android_boot_image_editor

6. Put your boot.img to current directory, then start gradle 'unpack' task:
* Rename this file to `boot.img`
* Linux/Mac: `./gradlew unpack`
* Windows: `.\gradlew.bat unpack`
7. Download `.cpio` file from Releases
* Rename this file to `ramdisk`
* Move it to `build/unzip_boot`
8. Pack the boot.img again
* Linux/Mac: `./gradlew pack`
* Windows: `.\gradlew.bat pack`
* You get the repacked boot.img at $(CURDIR):
```
boot.img.signed
```
9. Flash the new boot image
```
fastboot flash boot boot.img.signed
fastboot reboot recovery
```