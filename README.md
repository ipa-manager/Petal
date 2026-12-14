# Petal
Petal is a launcher built for Linux handhelds. It is touch-oriented and supports lots of different resolutions. I've personally been working on this for about three years (starting in October of 2023) and originally wanted to keep everything private but I decided why not document some of it. I might even release its source code, actually.

## What IS Petal
Petal is a launcher, in vein with Android's launcher3, but for Linux devices. I built it mainly for handhelds/smartphone projects that have a touchscreen (whether that be resistive or capacitive, I've only tested this on a capacitive screen but it works nicely on it)

For the most part it uses QML and C++ with a tiny bit of JavaScript (which is embedded in the QML, of course).

In terms of appearance, it looks quite similar to MD1 on Android 5.0 through 7.0, but it is very customizable. It uses a JSON file at /Internal/Modules/Launcher/Preferences/launcher_preferences to tweak the app icon corner radius, wallpaper blur and darkness levels, the dock height and blur and color, the status bar color, opacity and height... really everything can be tweaked in some way. Even really boring stuff you'd otherwise forget about has some customization (I doubt you'll be touching "DockAutoFadeIfAutoHideEnabledDuringTrayOpenAnimation", but it exists).

The filesystem isn't traditional, but is somewhat similar to iOS if you've ever seen its filesystem (which as an iOS tinkerer myself I love to experiment with legacy iOS devices). For example, main system applications are stored at /Installed/Global/ whereas custom applications installed by the user are located at /opt or /Users/(user)/Installed/.

RAM usage is wonky at times, I don't know why but idling it can be anywhere from 40MiB to 100MiB, which is still pretty reasonable but I wish I knew why the hell it does that.

## Who made this

Me. I did not use ANY AI WHATSOEVER. I'm not Tim Sweeney!

## Do you have any screenshots

Actually, yes! These will probably quickly become outdated as I work on this, but here are screenshots of build 0.7.1b4:

![Petal on the home screen](Screenshots/OrigamiOnHome.png)
![Petal in the app tray](Screenshots/OrigamiOnTray.png)
![Petal in its shitty browser on youtube, while i listen to the best soundtrack made by man](Screenshots/OrigamiOnBrowserwYoutube.png)
![Petal in its shitty browser on whatismybrowser.com](Screenshots/OrigamiOnBrowserwWIMB.png)

## Why does "Origami" keep appearing

Origami was the original name of the project, and I stuck with it until this year, 2026. I got curious and decided to search for trademarks and found a very unfortunate discovery... Microsoft made "Origami": Operating system for ultra-mobile PCs. Despite the fact that Microsoft retired this project around ~2010, they STILL HOLD THE TRADEMARK. Because Microsoft Origami was for "ultra-mobile PCs" and MY Origami is for mobile devices, I decided to can the name. I looked into Kirigami but found that KDE has a Linux QML tool called that, so I just gave up and started using Petal, which I was already using for the name of the underlying modified Linux kernel. To add salt to the wound, this very month RakuOS (the linux distro) added a desktop called Origami, which is very similar to my launcher! Damn you Microsoft and Raku I hate you both! (OK I don't hate you... I still hate Microsoft tho) You might still see some Origami branding here and there as I phase it out.

## How do applications work

Applications are located, as previously stated, in /Installed/Global for system-wide apps, and /opt or /Users/(user)/Installed/ for user-specific apps. All apps have the following structure:

AppData.json which at the very least requires an Executable, DisplayIcon, BundleID and DisplayName key. I recommend the app icons to be named in an easily understandable way, and all app icons for display should be 64x64. My apps (the system apps) use Application@64x64.png for the filename. The launcher itself fetches apps from the aforementioned locations, excluding /opt unless explicitly overriden. The reason for this is simply because I said so and I don't care. The launcher loads applications by finding all directories ending in .fold inside install directories (excluding /opt!), reading its DisplayIcon key and DisplayName, finding the matching image and reading the name, and loading it. Currently (as of 0.7.1b4), if an application lacks an icon file, it straight up doesn't load. I'm working on a way to load said app using a placeholder icon, as do Android and iOS.
