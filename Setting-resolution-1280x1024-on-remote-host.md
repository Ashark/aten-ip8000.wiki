When you are watching remote host screen, it is convenient to set its resolution to 1280x1024 - it is maximum of supported resolution by ip8000 that can be placed in a full hd screen. Setting this resolution allows you to avoid adjusting video zone in aten client viewer. So you could view all screen at once and your mouse is always in sync.

## In X11 mode
Just set 1280x1024 resolution in system settings.

## In tty mode
It is a problem, when remote monitor is bigger, in my case also full hd.

### When using nouveau driver
No need to disable kms. See [here](https://wiki.archlinux.org/index.php/Kernel_mode_setting#Forcing_modes).
Just add kernel parameter video=1280x1024 to your bootloader.
For early kms start (i.e. forcing this mode while in initramfs stage), edit /etc/mkinitcpio.conf by adding nouveau to MODULES=(...). Then run mkinitcpio -P.

I still do not know if tty resolution can be changed in the fly.