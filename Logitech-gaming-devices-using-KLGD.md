This how-to will explain how to build a kernel with the KLGD infrastructure and the modified Logitech driver for gaming wheels (hid-lg4ff-klgd), that is currently the only driver that has support for it.
This instructions are heavily based on [this Arch Linux wiki page](https://wiki.archlinux.org/index.php/Kernels/Compilation/Traditional), please take a look at that source if you want further information about the actual kernel compilation.

## Fetching the sources

Fetch the kernel source from http://www.kernel.org, it is recommended to use the 4.2 version because KLGD was created and tested using it, but other versions may work as well:

    $ wget -c https://www.kernel.org/pub/linux/kernel/v4.x/testing/linux-4.2-rc8.tar.xz

Note: If you desire to verify the download, check [kernel.org/signature](http://kernel.org/signature.html#using-gnupg-to-verify-kernel-signatures) for instructions on how to do this.

Copy the kernel source to your build directory, e.g.:

    $ cp linux-4.2-rc8.tar.xz ~/kernelbuild/

Unpack it:

    $ cd ~/kernelbuild
    $ tar -xvJf linux-4.2-rc8.tar.xz

Clone the KLGD and the lg4ff GitHub repositories:

    $ git clone https://github.com/MadCatX/LinuxFF-KLGDFF.git
    $ git clone https://github.com/edwin-v/hid-lg4ff-klgd.git
    $ git clone https://github.com/MadCatX/LinuxFF-KLGD.git

Note: The LinuxFF-KLGD repository has the framework itself, and the LinuxFF-KLGDFF repository has the KLGD plugin that handles force feedback.

## Copying the new files

These are the files that are going to be changed/created:

    linux-4.2-rc8
    |
    |--- drivers
    |    |
    |    --- hid
    |    |   |
    |    |   --- hid-lg4ff.c             (modified)
    |    |   --- hid-lg4ff.h             (modified)
    |    |   --- Kconfig                 (modified)
    |    |
    |    --- input
    |        |
    |        --- Kconfig                 (modified)
    |        --- Makefile                (modified)
    |        --- klgd_ff_plugin_p.h      (new, from LinuxFF-KLGDFF)
    |        --- klgd_ff_plugin.c        (new, from LinuxFF-KLGDFF)
    |        --- klgd.c                  (new, from LinuxFF-KLGD)
    |        --- klgdff.c                (new, from LinuxFF-KLGDFF)
    |    
    |--- include
        |
        –-- linux
            |
            –-- input
                |
                --- klgd.h              (new, from LinuxFF-KLGD)
                --- klgd_ff_plugin.h    (new, from LinuxFF-KLGDFF)

Replace the hid-lg4ff driver that come with the kernel sources with the one from the GitHub repository:

    $ cp hid-lg4ff-klgd/hid-lg4ff.* linux-4.2-rc8/drivers/hid/

Copy the klgd files to the kernel tree:

    $ cp LinuxFF-KLGD/klgd.c linux-4.2-rc8/drivers/input/
    $ cp LinuxFF-KLGD/klgd.h linux-4.2-rc8/include/linux/input/

    $ cp LinuxFF-KLGDFF/klgd_ff_plugin.c LinuxFF-KLGDFF/klgd_ff_plugin_p.h LinuxFF-KLGDFF/klgdff.c linux-4.2-rc8/drivers/input/
    $ cp FF/LinuxFF-KLGDFF/klgd_ff_plugin.h linux-4.2-rc8/include/linux/input/

Now we need to update the Kconfig files and the Makefile in the input directory, to do this use any text editor.

## Changes to the file drivers/hid/Kconfig

Open the file drivers/hid/Kconfig and search for the line:

    config LOGIWHEELS_FF

After “depends on HID_LOGITECH”, add the line “select INPUT_FF_KLGD”, it should be like this:

    config LOGIWHEELS_FF
            bool "Logitech wheels configuration and force feedback support"
            depends on HID_LOGITECH
            select INPUT_FF_KLGD
            default LOGITECH_FF
            help

## Changes to the file drivers/input/Kconfig

Now we need to add the KLGD option to the Kconfig located at drivers/input/, add it after the end of the INPUT_FF_MEMLESS config. It should look like this:

    config INPUT_FF_KLGD
            tristate "Support for force-feedback via KLGD"
            help
            Highly experimental alternative force-feedback implementation.

            If unsure, say N.

            To compile this driver as a module, choose M here: the
            modules will be called klgd and klgd_ff_plugin respectively.

## Changes to the file drivers/input/Makefile

Add the instructions for klgd compilation after the ffmemless one, like this:

    obj-$(CONFIG_INPUT_FF_MEMLESS)	+= ff-memless.o
    obj-$(CONFIG_INPUT_FF_KLGD)	+= klgd.o klgd_ff_plugin.o

## Changes to the klgd files

There are some adjustments that will be needed in the path of the include files.

### File drivers/input/klgd.c

Change the line:

    #include "klgd.h"

To:

    #include <linux/input/klgd.h>

### File include/linux/input/klgd_ff_plugin.h

Change the line:

    #include "../KLGD/klgd.h"

To:

    #include "klgd.h"

### File drivers/input/klgd_ff_plugin_p.h

Change the line:

    #include "klgd_ff_plugin.h"

To: 

    #include <linux/input/klgd_ff_plugin.h>

## Configuring the kernel

Enter the kernel directory and prepare the sources for compilation:

    $ cd linux-4.2-rc8
    $ make mrproper

This ensures that the kernel tree is absolutely clean. The kernel team recommends that this command be issued prior to each kernel compilation. Do not rely on the source tree being clean after unpacking.

To make things simpler, we will copy the configuration of the current running kernel, avoiding the complications of configuring it ourselves:

    $ zcat /proc/config.gz > .config

Rename your kernel version, to avoid replacing your existing one by mistake, here “-KLGD” will be used:

    $ make nconfig

    Go to “General setup  --->”
        “(-KLGD) Local version - append to kernel release”

And enable KLGD:

    Go to “General setup  --->” 
        “Input device support  --->”
            And make sure “Support for force-feedback via KLGD” is marked (with “M” or *)

Just to make sure, check if the Logitech driver is marked as well, the option is located at:

    “General setup  --->” 
        “HID support  --->”
            “Special HID drivers --->”
                “Logitech wheels configuration and force feedback support”

## Compiling

Warning: There's a problem to build the Nvidia driver with linux 4.2, if you have an Nvidia video card see [this post](https://forums.geforce.com/default/topic/849487/geforce-drivers/linux-v4-2-uses-gpl-only-symbol-flush_workqueue-/) for details and a temporary workaround until Nvidia update its driver.

Now we can finally compile it (it's a good time to go get a coffee, it will take a while):

    $ make

## Install modules

    # make modules_install

This copies the compiled modules into /lib/modules/[kernel version + CONFIG_LOCALVERSION]. This way, modules can be kept separate from those used by other kernels on your machine. 

## Copy the kernel to /boot directory

    # cp -v arch/x86/boot/bzImage /boot/vmlinuz-4.2.0-rc8-KLGD

## Make initial RAM disk

If you do not know what this is, please see: [Initramfs on Wikipedia](http://en.wikipedia.org/wiki/Initrd) and [mkinitcpio](https://wiki.archlinux.org/index.php/Mkinitcpio).

    # mkinitcpio -k 4.2.0-rc8-KLGD -c /etc/mkinitcpio.conf -g /boot/initramfs-4.2.0-rc8-KLGD.img

You are free to name the /boot files anything you want. However, using the [kernel-major-minor-revision] naming scheme helps to keep order if you:

* Keep multiple kernels
* Use mkinitcpio often
* Build third-party modules.

If you are using LILO and it cannot communicate with the kernel device-mapper driver, you have to run modprobe dm-mod first.

## Bootloader configuration

Add an entry for your new kernel in your bootloader's configuration file - see [GRUB](https://wiki.archlinux.org/index.php/GRUB), [LILO](https://wiki.archlinux.org/index.php/LILO), or [GRUB2](https://wiki.archlinux.org/index.php/GRUB2) for examples. In grub2 the command will be similar to:

    # grub-mkconfig -o /boot/grub/grub.cfg

## Using the NVIDIA proprietary driver with your custom kernel

This section is provided only for convenience in case you has an Nvidia card and use the proprietary drivers, because you won't be able to start X before reinstalling or replacing it with the Nouveau driver, but for detailed instructions please consult a tutorial specific about this subject, and/or the Nvidia manual for your driver version.

Download the appropriate file for your video card from <http://www.nvidia.com> before you reboot into the compiled kernel. You can then reboot and select the kernel you just compiled in the bootloader screen, but don't boot into it right now, first add “1” to the end of the kernel line (in grub you would press the 'e' key to edit), in order to boot in runlevel 1. It should look similar to this:

    linux	/boot/vmlinuz-linux root=UUID=9e0993ce-1cfc-416e-91a3-a4406e02d90c rw quiet 1

Boot and navigate to the directory where you downloaded the driver.

Give execution permission to it, and run (replace the driver name with the one you downloaded):

    # chmod u+x NVIDIA-Linux-x86_64-349.16.run
    # ./NVIDIA-Linux-x86_64-349.16.run

Follow the steps in the installer, if asked is generally a good idea to install the 32 bit libraries and let it generate an xorg.conf file. After the installation, reboot:

    # reboot

And that's all, to test the force feedback you can use a tool like [FFBChecker](https://github.com/MadCatX/FFBChecker), [QforceStudio](https://github.com/Logitech/qforcestudio), or even Windows games under wine.


If you find something wrong with this how-to please file an issue.

## License

This document is available under the [GNU Free Documentation License](http://www.gnu.org/copyleft/fdl.html) 1.3 or later.
