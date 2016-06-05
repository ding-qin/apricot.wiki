1. Download Ubuntu iso from : http://www.ubuntu.com/download/desktop , and install it as per normal.
2. After installation of Ubuntu, log in and open terminal, type:
`sudo apt-get update
sudo apt-get install open-vm-tools open-vm-tools-desktop`
And then restart the VM after installation.
3. [optional] Install terminator
`sudo apt-get terminator`
4. [optional] Install Atom text editor
`cd ~/Downloads
wget https://github.com/atom/atom/releases/download/v1.7.4/atom-amd64.deb
sudo dpkg --install atom-amd64.deb`