# The GUI Frontend

After jailm8 version 0.9.9.3, a gui was release (refined to a decent level by 0.9.9.4). This GUI is also made by me, but inspired by the work of the "friend" that inspired me to make jailm8 in the first place.

To get started, download the latest version of the frontend from [here](https://github.com/SarKaa/jailm8-windows/releases)

When you run it, if you don't have the backend downloaded, it will lock you out. It will ask you if you want to download it. If you click yes, it will (duh) and let you into the app. Please note that multiple instances of the backend can cause crashes (they are disabled from release 0.9.9.4 anyways).

It is a simple tool bar, with drop down menus, and links to places if you need help. You can find the link to my discord support server, and find the docs (this thing your reading now) from the app. Most simple functions catch the output from the backend show the output as a text box. 

Some functions, like ID and stats show all the output in a single box. This looks neater and works better for its purpose. Some functions, however, show each line of the output in a separate text box. I only chose to do this for some functions as they have one line output, and it looks ugly if there's the downloading and done text. By showing it as separate text boxes, it also serves an extra purpose: to tell you when a download begins and ends.

The GUI is not the best written app, it has bugs and problems, and frankly, I don't see why you can't use the cli version of the app, although it is much easier to just click a button than to type a command. Either way, this is very early in beta, so be prepared for a lot more bugs than the cli.

## Known problems
The app can crash if the backend outputs too large a string (either if a line has more than 256 characters, or if the entire output has more than 1026 characters)

The pair list function (in the Pairing tools submenu) can sometimes show an empty box, I have no idea whats causing it, but it seems to happen whatever I try. I am trying to fix it.

The GUI will bug out if you run a program needing Apple Mobile Device Support 64, and you don't have it installed. Please ensure you have it installed by checking the stats function. If you don't have it installed, you can use the AMDS function to install it.