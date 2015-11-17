# udev commands for developers

Ivan Drucker submitted this in late October 2015 as [#29](https://github.com/RasppleII/a2server/issues/29):

>How to observe UDEV events
>```bash
>sudo udevadm monitor --environment --udev
>```
>
>How to re-scan udev after changing rules:
>```bash
>sudo udevadm trigger --action=change
>```