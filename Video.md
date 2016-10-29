#Hardware Acceleration

1. Install the `libva-intel-driver` package:
        
        pacman -S libva-intel-driver
        
    - When asked select `mesa-libgl` as the `libgl` provider.
2. Verify that you have support for VA-API:
        
        vainfo
        
#Xorg

1. Install the following packages:
        
        pacman -S xorg-server xorg-xinit xorg-xrandr xorg-twm xorg-xclock xterm
        
    - When asked select `xf86-input-libinput`.
    - Note that you only need the `xorg-twm`, `xorg-xclock`, and `xterm` packages if you wish to run a bare-bones X server via `startx`.
2. 