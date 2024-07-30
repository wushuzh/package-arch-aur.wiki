Do the following once:

1. Install essential packages `pacman -S devtools`
2. create chroot folder `mkdir ~/chroot`
3. create the base chroot environment
```
CHROOT=$HOME/chroot
mkarchroot $CHROOT/root base-devel
```
4. create aur package build folder `mkdir ~/aurbuild`

Do the following every time:

1. sync the system up-to-date 
```
CHROOT=$HOME/chroot
arch-nspawn $CHROOT/root pacman -Syu
```

2. clone aur package repo or curl the latest snapshot
```
cd ~/aurbuild
curl -L -O https://aur.archlinux.org/cgit/aur.git/snapshot/olivetin.tar.gz
tar xvf olivetin.tar.gz
cd olivetin
``` 

3. launch the package building
```
cd ~/aurbuild/olivetin
CHROOT=$HOME/chroot
makechrootpkg -c -r $CHROOT
```
