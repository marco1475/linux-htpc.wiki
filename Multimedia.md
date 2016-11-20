#mplayer

1. Install the `mplayer` package:
        
        sudo pacman -S mplayer
        
2. Test that `mplayer` works:
        
        mplayer -ao alsa:device=hw=0.8 <file>
        

#mpd

1. Install the `mpd` and `ncmpcpp` packages:
        
        sudo pacman -S mpd ncmpcpp
        
2. Add the `mpd` user to the group `audio`:
        
        sudo gpasswd -a mpd audio
        
3. Edit the `/etc/mpd.conf` configuration file:
        
        
#Emby

1. Install the `emby-server` package:
        
        sudo pacman -S emby-server
        
2. Start the `emby-server` service and make sure it is started at boot:
        
        sudo systemctl start emby-server.service
        sudo systemctl enable emby-server.service
        
3. Finish the server setup using a web browser by navigating to `http://<server>:8096/`.