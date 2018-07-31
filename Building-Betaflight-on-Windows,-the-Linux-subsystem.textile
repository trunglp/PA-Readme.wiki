Your PC must be running a 64-bit version of Windows 10 Anniversary Update or later (build 1607+).

sudo apt install python curl -y
sudo apt install git
git clone https://www.github.com/betaflight/betaflight
sudo apt install build-essential
make arm_sdk_install
make OMNIBUS
