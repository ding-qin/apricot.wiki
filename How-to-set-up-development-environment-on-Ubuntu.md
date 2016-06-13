1. Download Ubuntu iso from : http://www.ubuntu.com/download/desktop , and install it as per normal.
<p> Memory: 2G<br/>
Hard disk: 20G
2. Install Git
<p>`sudo apt-get install git`
3. After installation of Ubuntu, log in and open terminal, type:
<p>`sudo apt-get update`<br/>
`sudo apt-get install open-vm-tools open-vm-tools-desktop`
<p>And then restart the VM after installation.
4. Install tools
<p>`curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -`<br/>
`sudo apt-get install -y nodejs`<br/>
`sudo npm install --global npm@latest`<br/>
`sudo npm install --global yo bower grunt-cli generator-karma`<br/>
`sudo npm install karma jasmine-core phantomjs-prebuilt karma-chrome-launcher karma-firefox-launcher --save-dev`<br/>
`sudo apt-get install ruby-full ruby-dev`<br/>
`sudo gem update --system`<br/>
`sudo gem install compass`
5. Clone repository
<p>`mkdir ~/Development`<br/>
`cd ~/Development`<br/>
`git clone https://github.com/ding-qin/apricot.git`
6. Install Chrome browser. (It's required by unit test, otherwise you need to modify the karma.conf.js to use different browser)
<p>`sudo aptitude install libappindicator1`<br/>
Go to http://www.google.com/chrome to download deb file<br/>
`sudo dpkg --install google-chrome-stable_current_amd64.deb`
7. Run
<p>`cd ~/Development/apricot`<br/>
`grunt serve`
<p> Run test
<p>`grunt test`
8. [optional] Install terminator
<p>`sudo apt-get install terminator`
9. [optional] Install Atom text editor
<p>`cd ~/Downloads`<br/>
`wget https://github.com/atom/atom/releases/download/v1.7.4/atom-amd64.deb`<br/>
`sudo dpkg --install atom-amd64.deb`
<p>To launch atom editor, just type:
<p>`atom`
You may also consider to install below packages via 'Packages -> Settings View -> Install Packages/Themes
a) atom-beautify
b) angularjs 
10. Display git branch in terminal
<p>`vi ~/.bashrc`<br/>
uncomment this:
<p>`#force_color_prompt=yes`
<p>add this to the bottom:
<p>`parse_git_branch() {
 git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/(\1)/'
}
if [ "$color_prompt" = yes ]; then
 PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[01;31m\]$(parse_git_branch)\[\033[00m\]\$ '
else
 PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w$(parse_git_branch)\$ '
fi
unset color_prompt force_color_prompt`