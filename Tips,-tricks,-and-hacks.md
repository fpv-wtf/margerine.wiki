This page will have instructions for cool things to do with your DJI gear.

## Editing files on the device
Once connected to goggles or airunit via `adb`, you have busybox to your disposal. Unfortunately most of the functions are not symlinked, but it is easy to do so yourself:

```
ln -s /sbin/busybox /system/bin/vi
```

Instead of running:

```
busybox vi /path/to/file
```

You can now run:

```
vi /path/to/file
```

The same can be done for other `busybox` functions you are interested in like `ping`, `unzip`, `wget` or `less`. A full set of functions will be shown if you simply run `busybox` without any parameters.

> Those symlinks will persist between reboots and powercycles.