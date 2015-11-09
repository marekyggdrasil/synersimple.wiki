# Troubleshooting

On this wiki page we will list common issues and tutorials how to fix them

## Error: `EACCES`

If you get following error message once you launch `master.js`.

`Error: EACCES, open '/dev/input/event*'`

It means that in your system input devices belong to `root`, to quickly verify this you should use:

`ls -l /dev/input/`

Example output that makes your `synersimple` server require root priviliges:

```
crw-r----- 1 root root 13, 64 lis  9 17:11 event0
crw-r----- 1 root root 13, 65 lis  9 17:11 event1
crw-r----- 1 root root 13, 66 lis  9 17:11 event2
crw-r----- 1 root root 13, 67 lis  9 17:11 event3
crw-r----- 1 root root 13, 68 lis  9 17:11 event4
crw-r----- 1 root root 13, 69 lis  9 17:11 event5
crw-r----- 1 root root 13, 70 lis  9 17:11 event6
crw-r----- 1 root root 13, 71 lis  9 17:11 event7
crw-r----- 1 root root 13, 72 lis  9 17:11 event8
crw-r----- 1 root root 13, 73 lis  9 17:11 event9
crw-r----- 1 root root 13, 63 lis  9 17:11 mice
crw-r----- 1 root root 13, 32 lis  9 17:11 mouse0
crw-r----- 1 root root 13, 33 lis  9 17:11 mouse1
crw-r----- 1 root root 13, 34 lis  9 17:11 mouse2
```
Launching `synersimple` as root is NOT recommended. Proper way of solving this issue is creating a `plugdev` group, adding your user to this group and creating proper udev rules that grant your user privileges of reading from those input devices.