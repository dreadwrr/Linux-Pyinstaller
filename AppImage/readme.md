
Copy the contents Documents, Licenses, Resources, _internal, config, scripts, src and main
to
./Recentchanges.AppDir/usr/bin/

Download and run the appimagetool-x86_64.AppImage

cd /usr/local/recentchanges <br>
sudo chmod +x /home/guest/Downloads/appimagetool-x86_64.AppImage <br><br>
ARCH=x86_64 /home/guest/Downloads/appimagetool-x86_64.AppImage /usr/local/recentchanges/Recentchanges.AppDir/

the contents of Recentchanges.AppDir can be cloned from the repo or downloaded from the Recentchanges.AppDir.tar.gz file in the pyinstaller release repo

this should put Recentchanges-x86_64.AppImage in the correct spot. <br>

Finally <br>
chown root:root Recentchanges-x86_64.AppImage <br>
also chown root:root /usr/local/recentchanges <br><br>
The folders in /usr/local/recentchanges can then be removed except the Resources folder as it needs to load the icon and cant if its inside the appimage because it closes too quickly when running watchdog. <br><br>


ensure app_image= is app_image="/usr/local/recentchanges/Recentchanges-x86_64.AppImage" in both launcher scripts <br>

also optionally the following can be added to the launchers which just makes sure the appimage is named properly. <br>
```
/usr/local/recentchanges/recentchanges
ln 19 [ "${1%.AppImage}" != "$1" ] && { echo "invalid appimage name has to be $app_image" ; exit 1 ; }

/usr/local/recentchanges/set_recent_helper
ln 11 [ "${1%.AppImage}" != "$1" ] && { echo "invalid appimage name has to be $app_image" ; exit 1 ; }
```
