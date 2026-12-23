
Copy the contents Documents, Licenses, Resources, _internal, config, scripts, src and main
to
./Recentchanges.AppDir/usr/bin/

Download and run the appimagetool-x86_64.AppImage

cd /usr/local/recentchanges <br>
ARCH=x86_64 /usr/local/recentchanges/appimagetool-x86_64.AppImage /usr/local/recentchanges/Recentchanges.AppDir/

this should put Recentchanges-x86_64.AppImage in the correct spot. Then keep a copy of Resources folder here as it needs to load the icon and cant if its inside the appimage because it closes too quickly when running watchdog.
