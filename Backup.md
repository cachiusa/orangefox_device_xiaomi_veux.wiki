## What to backup?
- The following partitions:
```
boot
vendor_boot
dtbo
```
- You need a PC to store them and to run `fastboot`

## How to backup?
### If you have root
```
adb shell su -c mkdir -p /sdcard/backup
adb shell su -c dd if=/dev/block/bootdevice/by-name/boot_<slot> of=/sdcard/backup/boot.img
adb shell su -c dd if=/dev/block/bootdevice/by-name/vendor_boot_<slot> of=/sdcard/backup/vendor_boot.img
adb shell su -c dd if=/dev/block/bootdevice/by-name/dtbo_<slot> of=/sdcard/backup/dtbo.img
adb pull /sdcard/backup
```
where `<slot>` is your current boot slot

### If you have custom recovery
- Select [Backup] button on main recovery screen
- Select the partitions
- Confirm backup
- Copy it to PC / flash drive / SD card

### If you have AOSP ROM package
- https://github.com/ssut/payload-dumper-go

### If you have MIUI/HyperOS ROM package
- Find them in the package, usually in `images/`