When you turn on a computer for the first time, changes to the filesystem are stored in RAM and are not saved after rebooting, you can fix this by setting up a hard drive to store your files across reboots.

1. Turn off the computer if it is not already off.
2. Insert a hard drive into the first disk slot in your computer.
3. Turn the computer on and login as root.
4. Run `setup-disk.sh /dev/vdc`.
5. Confirm that you want to erase the disk.
6. Confirm the reboot.

Now changes you make to the filesystem will be saved as long as the hard drive you setup is in the first slot of that computer.