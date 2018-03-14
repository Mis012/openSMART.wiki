Welcome to the openSMART wiki!

# The reversing process
here I will try to sum up how and what I've found out.
## HID descriptors
Ok, so the first thing you should do when you are reverse engineering a USB protocol is to MITM (man in the middle) the communication between the official driver and the device. But, you don't always have your laptop with you when you want to examine some interesting device. So, why not look if the people who made the device did the right thing and tried to use generic HID stuff? The digitizer definitely works without drivers, and LEDs are in the standard, as well as buttons, and the pen IR sensors are also quite button-like for the purpose of HID communication. As for the firmware update, I suppose there's no generic way of doing that, so for this and other purposes, they would probably implement a vendor specific pipeline in the HID descriptor. If you're wondering why the computer would need to control the LEDs, remember that it's the same with keyboards. It probably makes more sense there, but it is likely based on some universally applicable principle. And, it would be cool to play with the LEDs, so I just hoped.

***

For getting the descriptor, I just used my android phone. It comes with a way of getting a HID descriptors, but where's the fun in that? More importantly, it was some time before I'd see the subject, so I didn't need to hurry. Anyway, I compiled, after some trial and lots of error, the true lsusb (the one in busybox sucks), and used it to dump some descriptors. You can look at the result here: https://github.com/Mis012/openSMART/blob/master/HID_descriptor_dump.txt

***
continuation tomorrow :)