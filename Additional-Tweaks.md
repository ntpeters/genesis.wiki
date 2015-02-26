#Additional Tweaks
Manual tweaks not included in the automated scripts.

##Fix GTK2 Dark Theme
Copy the `gtk-2.0` folder from the desired theme to your current theme folder:
```
mv /usr/local/share/themes/$CUR_THEME/gtk-2.0 /usr/local/share/themes/$CUR_THEME/gtk-2.0_backup
cp -r /usr/local/share/themes/$SEL_THEME/gtk-2.0 /usr/local/share/themes/$CUR_THEME
```
Where `CUR_THEME` is the current them in use, and `SEL_THEME` is your selected theme to use for GTK2.

###GTK2 Dark Themes

[Elementary Dark](http://satya164.deviantart.com/art/elementary-Dark-GTK3-Theme-244257862)

[FlatStudioDark](http://gnome-look.org/content/show.php/?content=154296)

[Boje](http://nale12.deviantart.com/art/Boje-1-2-1-342853818?q=gallery%3Anale12%2F34824214&qo=7)

[OMG_Suite](http://nale12.deviantart.com/art/OMG-Suite-288398137?q=gallery%3Anale12%2F34824214&qo=9)

##Fix Lid Close Suspend
In `/etc/systemd/logind.conf` uncomment/add the following line:
`HandleLidSwitch=suspend`

##Fix Nvidia Graphics Corruption On Wake
`Alt+F2 => r => Return`
OR
`gnome-shell --display=:0 --replace`

###Automate
Add script to directory:
`/etc/systemd/system-sleep/`

Script Contents:
`[ “$1” = “post” ] && gnome-shell --display=:0 –replace`

**Issues:** Currently causes `gnome-shell` to crash. Unsure of the cause.

##Fix Launcher Shortcuts (IntelliJ/Android Studio)
TODO

##Gnome Tweaks
TODO

##Google Chrome Tweaks
TODO