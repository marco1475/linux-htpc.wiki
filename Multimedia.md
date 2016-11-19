#mplayer

1. Install the `mplayer` package:
        
        sudo pacman -S mplayer
        
2. Test that `mplayer` works:
        
        mplayer -ao alsa:device=hw=0.8 \<file\>
        

#mpd

#Emby

1. Install the `emby-server` package:
        
        sudo pacman -S emby-server
        
2. Start the `emby-server` service and make sure it is started at boot:
        
        sudo systemctl start emby-server.service
        sudo systemctl enable emby-server.service
        
3. Finish the server setup using a web browser by navigating to `http://\<server\>:8096/`.