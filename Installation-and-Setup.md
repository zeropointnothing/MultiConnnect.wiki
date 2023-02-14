# Installation

Installation is as simple as downloading the folder from here. Make sure not to touch any file other than multiconnect.exe! These are all important modules and libraries for the program to run correctly. (and believe me, it was not easy to get them all there and fully functional)

# Setup

After installing MultiConnect, run MultiConnect.exe. You should see the prompt `Enter your IPv6 Address: > ` appear in a terminal. If you do not know how to find this, follow this next step. If you do, skip it and enter the address.

### Finding your IPv6 address

Open a new terminal (cmd) and type in `ipconfig` and press enter. You should see a lot of different things, but don't worry, we're only here for one thing and it's easy to find. Among the info, find the IPv6 value. Next to it, you should see something like this: `2001:0db8:0000:0000:0000:8a2e:0370:7334` (look for this format. your numbers will be different). This is the address you'll need, so copy it down.

### Activating the local server

After you have this, paste it in the prompt and press Enter. If all went well, you should see a few lines appear. Find the line that tells you where uvicorn is running. It should be a web address that looks like this: http://[(your ipv6 address)]:(the port it is running on.) This is how you communicate with the computer that is hosting MultiConnect. To use this, simply enter the url into either your web browser or another program if you are using this for one.

And you're done! If everything is working correctly, the url should lead you to a page that displays "Hello, world!" and your console should react. (Do not close it until you're done using MultiConnect!). To view all commands, add a /docs to the url. An automatically generated page should appear with details on the available commands.

NOTE: Do not share the URL to anyone you do not trust! If they can connect to it, they will be able to make remote actions against your will!

# MCGUI

mcgui is MultiConnect's partner program and is used to give interaction with the host computer a nicer, more modern look than just json data in a terminal.

Connecting to your host pc using mcgui is simple. Just enter the URL you'd normal enter into the webbrowser and click 'CONNECT'. If all is successful, you should see the button change to 'RUN COMMAND' and two new fields appear. After that, simply enter your command (WITHOUT THE SLASH) into the first field and your arguments in the second field. Remember, arguments are separated by & symbols. (Note, you do not have to put in the ?. This is accounted for already.)

DEV NOTE: For anyone modifying this program, if you change the root response, make sure to change it in mcgui as well. It uses the response to verify that the host is responding, and it is actually MultiConnect at the other end.