### macOS ⇩
```
cd ~
mkdir src
cd src
git clone --recurse-submodule https://github.com/CloverHackyColor/CloverBootloader.git
cd CloverBootloader
./buildme
```
### Ubuntu 19.10 ⇩
```
sudo apt install build-essential nasm uuid-dev genisoimage
cd ~/Desktop/
git clone --recurse https://github.com/CloverHackyColor/CloverBootloader.git
cd CloverBootloader
../edksetup.sh
./ebuild.sh -fr
```