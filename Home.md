# Welcome to the jailm8-windows wiki!

# Backstory
Jailm8 started off as a minimal linux os, built with running checkra1n for windows users in mind. You might know bootra1n and checkn1x, jailm8 was like them. What made it different was the addition of various different tools, such as the project sandcastle tools and irecovery tools. Everything was going very well, until a friend asked me to try and package the jailm8 image into a small windows tool, running off qemu. That worked to an extent, but there was a serious lack of tools for forwarding usb connections in qemu on windows, so that project was abandoned. A few months later, when checkra1n was near its release for windows, the same friend asked me what people would do when checkra1n is released for windows, I told him that jailm8, checkn1x and bootra1n would all become obsolete (bootra1n already had). Then he asked me what they would do regarding the extra tools I had in jailm8, after all, it was the thing that set it apart from checkn1x. That got me thinking, I could make a small app that would download all the required files, and make a small user interface for those tools. The only problem was, there was a massive gap in the jailbreaking scene for native windows builds of tools. Most open source tools could easily be ported to windows with cygwin, so I couldn't see why there wasn't any support. I got to work, compiling different tools, some easier than others (project sandcastle 😢), and making a windows app to bring it all together.

# What is it?
There are various different jailbreaking tools out there, but very few for windows. This small executable (jailm8.exe) downloads pre-compiled builds of some of these tools. The app itself can run some of these tools, but other tools are a bit harder to incorporate, so there is an option to download them to the working directory and use them yourself.

# What is this github repo for
The files jailm8.exe downloads need to be hosted somewhere, so I thought I could hit 2 birds with 1 stone, and uploaded the required files here. Some important files such as the menu are also included, just for guidance.

# Lets begin
Contents:

[project sandcastle](https://github.com/SarKaa/jailm8-windows/wiki/Project-Sandcastle)

[Libimobiledevice](https://github.com/SarKaa/jailm8-windows/wiki/Libimobiledevice)