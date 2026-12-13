# Petal
Petal is a launcher built for Linux handhelds. It is touch-oriented and supports lots of different resolutions. I've personally been working on this for about three years (starting in October of 2023) and originally wanted to keep everything private but I decided why not document some of it. I might even release its source code, actually.

# What IS Petal
Petal is a launcher, in vein with Android's launcher3, but for Linux devices. I built it mainly for handhelds/smartphone projects that have a touchscreen (whether that be resistive or capacitive, I've only tested this on a capacitive screen but it works nicely on it)

For the most part it uses QML and C++ with a tiny bit of JavaScript (which is embedded in the QML, of course).

In terms of appearance, it looks quite similar to MD1 on Android 5.0 through 7.0, but it is very customizable. It uses a JSON file at /Internal/Modules/Launcher/Preferences/launcher_preferences to tweak the app icon corner radius, wallpaper blur and darkness levels, the dock height and blur and color, the status bar color, opacity and height... really everything can be tweaked in some way. Even really boring stuff you'd otherwise forget about has some customization (I doubt you'll be touching "DockAutoFadeIfAutoHideEnabledDuringTrayOpenAnimation", but it exists).

The filesystem isn't traditional, but is somewhat similar to iOS if you've ever seen its filesystem (which as an iOS tinkerer myself I love to experiment with legacy iOS devices). For example, main system applications are stored at /Installed/Global/ whereas custom applications installed by the user are located at /opt or /Users/(user)/Installed/.

RAM usage is wonky at times, I don't know why but idling it can be anywhere from 40MiB to 100MiB, which is still pretty reasonable but I wish I knew why the hell it does that.

# Who made this

Me. I did not use ANY AI WHATSOEVER. I'm not Tim Sweeney!
