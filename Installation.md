## Important notes
* Read the build notes, and make sure you read it every time a new build is released.
* Your warranty is now void.
* Do not flash [Positron Kernel](https://t.me/PositronKernel) on this recovery, you WILL soft brick the device doing so. 
  * If you are using this kernel, do not use this custom recovery
  * If you really want to use this kernel, make sure it is built with `CONFIG_INITRAMFS_FORCE` disabled
* If the device is stuck in bootloader mode, [read this guide](https://github.com/cachiusa/orangefox_device_xiaomi_veux/wiki/Recover-from-soft%E2%80%90brick)

## Instructions
1. [Backup](/cachiusa/orangefox_device_xiaomi_veux/wiki/Backup). Do this on a computer
2. Identify your variant

|Variant|Current ROM|Note|
|---|---|---|
|[Type I](/cachiusa/orangefox_device_xiaomi_veux/wiki/Installation-%E2%80%90-Type-I)<br>(vendor_boot)|AOSP (2024 and later builds)|https://xdaforums.com/t/vendor_boot-roms.4575777|
|[Type II](/cachiusa/orangefox_device_xiaomi_veux/wiki/Installation-%E2%80%90-Type-II)<br>(boot)|MIUI/HyperOS<br>Ports & mods|Disable VBMeta verification before flashing|

