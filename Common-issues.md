## Common issues

### Cannot lock down 107341338 byte memory area (Cannot allocate memory)
Open a terminal and execute the following command : `usermod -a -G audio YOURNAMEUSER`

### ERROR GoXLR_Source_Chat:XXX not a valid port
Go to Windows and load your profile to your GoXLR and make sure when rebooting into Linux, the GoXLR does not power reset.
> GoXLR Mini: You will need a powered USB hub or a USB port on your Motherboard that supplies power even when the computer reboots/powers off

### My audio is stuttering / skipping?
Make sure you are running Kernel **5.11 or newer**.

### My channels are muted and I can't unmute them
The buttons don't work on Linux atm, you can only unmute the channels from Windows.
