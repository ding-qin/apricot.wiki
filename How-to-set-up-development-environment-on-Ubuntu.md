1. Download Ubuntu iso from : http://www.ubuntu.com/download/desktop , and install it as per normal.
2. Install Git
<p>`sudo apt-get install git`
3. After installation of Ubuntu, log in and open terminal, type:
<p>`sudo apt-get update`<br/>
`sudo apt-get install open-vm-tools open-vm-tools-desktop`
<p>And then restart the VM after installation.
4. Install Node.js
<p>`curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -`<br/>
`sudo apt-get install -y nodejs`<br/>
`sudo npm install --global npm@latest`<br/>
`sudo npm install --global yo bower grunt-cli`


4. [optional] Install terminator
<p>`sudo apt-get terminator`
5. [optional] Install Atom text editor
<p>`cd ~/Downloads`<br/>
`wget https://github.com/atom/atom/releases/download/v1.7.4/atom-amd64.deb`<br/>
`sudo dpkg --install atom-amd64.deb`
<p>To launch atom editor, just type:
<p>`atom`
6. 