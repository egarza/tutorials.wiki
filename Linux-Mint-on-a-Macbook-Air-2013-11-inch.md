# Linux Mint on a Macbook Air 2013 11 inch

This is how I installed Linux Mint on my old MacBook Air 2013 11 inch laptop. I ran into some issues that are important to consider and correct.

## Make bootable USB with the ISO

I followed the Linux Mint [Tutorial](https://linuxmint-installation-guide.readthedocs.io/en/latest/burn.html).
For this I downloaded the latest Linux Mint version and used [Etcher](https://etcher.balena.io/) on Windows.

## Live USB

To boot with the Live USB, click the Option (Alt) key while booting. From there I ran into the first issue. When you but Live Linux Mint, and try to install it, it didn't find the harddrive. I found that the issue has to do with Intel Virtualization On in Linux. So first, when booting using the Live Linux Mint, during the bootloader you have to click `e` then insert `intel_iommu=off` right before the `--`. Then click F10 or in my case the volume down key. After that it will load the Live Linux Mint and then you can install Linux Mint on the right HDD.

## Booting not Working

When I tried to boot after instalation, it went right to BusyBox, telling me something was wrong. The error I forgot to save, but the Internet said it was because the laptop was trying to boot using the USB. 

So I again booted using the Live Linux Mint USB, and make sure to use the intel fix again otherwise it won't work. 

We need WiFi for this and you will notice it doesn't have. If you have ethernet, you can use it. What I did was to use `Device Manager` and install the `Broadcomm Drivers`. After that, connected to my WiFi.

Inside, go to `Adminitration>Boot Repair`and run the Standard repair. It should appear, otherwise, it means it didn't find the harddrive again. 

After the repair, reboot. It will say Ubuntu in the Bootloader, no matter. And then it won't boot again, it will go to BusyBox with another error. 

To fix this last part, we need to make sure it recognizes the hard drive, and the only way to do it is turning off Intel Virtualization. For this, once you are in the boot loader and it says `Ubuntu`, click `e` for emacs and add  `intel_iommu=off` in the line where it says `linux` at the end after it says `quite` and `splash`. Then click F10 again. It will boot fine, but we need to make a permanent change to Grub.

## Edit Grub

Once it boots correctly, install WiFi again as before, because we only did it in the live USB. Then go to the terminal and `sudo nano /etc/default/grub`. Add the line `intel_iommu=off` on the `GRUB_CMDLINE_LINUX_DEFAULT` line, inside the quotes and right after `quite splash`. 

Save the file with `nano` and finally update Grub

`sudo update-grub`

After that, boot again and it should now boot normally.

Enjoy!

## Problems

Ran into a similar problem to this

```
Building module:
Cleaning build area...
make -j8 KERNELRELEASE=6.17.0-14-generic KVER=6.17.0-14-generic...(bad exit stat
us: 2)
Error! Bad return status for module build on kernel: 6.17.0-14-generic (x86_64)
Consult /var/lib/dkms/broadcom-sta/6.30.223.271/build/make.log for more informat
ion.
dkms autoinstall on 6.17.0-14-generic/x86_64 failed for broadcom-sta(10)
Error! One or more modules failed to install during autoinstall.
Refer to previous errors for more information.
 * dkms: autoinstall for kernel 6.17.0-14-generic
   ...fail!
run-parts: /etc/kernel/header_postinst.d/dkms exited with return code 11
dpkg: error processing package linux-headers-6.17.0-14-generic (--configure):
 installed linux-headers-6.17.0-14-generic package post-installation script subp
rocess returned error exit status 11
Setting up linux-headers-6.17.0-19-generic (6.17.0-19.19~24.04.2) ...
/etc/kernel/header_postinst.d/dkms:
 * dkms: running auto installation service for kernel 6.17.0-19-generic```

It seems the broadcom drivers for MacBook Air were not updated and wouldn't automatically update.

I found the solution here: [Solution](https://forums.linuxmint.com/viewtopic.php?t=465649)

Which was just to download the newest codecs, then install.

```
wget https://archive.ubuntu.com/ubuntu/pool/restricted/b/broadcom-sta/broadcom-sta-dkms_6.30.223.271-23ubuntu1.2_all.deb
sudo apt install ./broadcom-sta-dkms_6.30.223.271-23ubuntu1.2_all.deb
```

This solved all my issues.
