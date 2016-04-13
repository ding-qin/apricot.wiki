# Launch Terminal, select Shell -> New Tab -> Homebrew
> brew update<br/>
> brew doctor

# Fix the permission issue
> mkdir "${HOME}/.npm-packages"<br/>
> vi ~/.npmrc
# add below to the ~/.npmrc
> prefix=${HOME}/.npm-packages<br/>
> vi ~/.bashrc
# add below to the ~/.bashrc
> NPM_PACKAGES="${HOME}/.npm-packages"<br/>
> PATH="$NPM_PACKAGES/bin:$PATH"<br/>
> unset MANPATH # delete if you already modified MANPATH elsewhere in your config<br/>
> export MANPATH="$NPM_PACKAGES/share/man:$(manpath)"<br/>

# Get the latest npm
> npm install --global npm@latest

# if you hit exception similar as below
> Unknown:~ qinding$ npm install --global npm@latest<br/>
> npm WARN checkPermissions Missing write access to /Users/qinding/.npm-packages/lib/node_modules/npm/node_modules/request<br/>
> npm WARN checkPermissions Missing write access to /Users/qinding/.npm-packages/lib/node_modules/npm<br/>
> npm WARN checkPermissions Missing write access to /Users/qinding/.npm-packages/lib/node_modules/npm/node_modules
> request@2.65.0 node_modules/npm/node_modules/request<br/>
> /Users/qinding/.npm-packages/lib
└── npm@3.5.2 <br/>

> npm ERR! Darwin 15.2.0<br/>
> npm ERR! argv "/usr/local/bin/node" "/usr/local/bin/npm" "install" "--global" "npm@latest"<br/>
> npm ERR! node v4.2.2<br/>
> npm ERR! npm  v3.3.12<br/>
> npm ERR! path /Users/qinding/.npm-packages/lib/node_modules/npm/node_modules/request<br/>
> npm ERR! code EACCES<br/>
> npm ERR! errno -13<br/>
> npm ERR! syscall access<br/>

> npm ERR! Error: EACCES: permission denied, access '/Users/qinding/.npm-packages/lib/node_modules/npm/node_modules/request'<br/>
> npm ERR!     at Error (native)<br/>
> npm ERR!  { [Error: EACCES: permission denied, access '/Users/qinding/.npm-packages/lib/node_modules/npm/node_modules/request']<br/>
> npm ERR!   errno: -13,<br/>
> npm ERR!   code: 'EACCES',<br/>
> npm ERR!   syscall: 'access',<br/>
> npm ERR!   path: '/Users/qinding/.npm-packages/lib/node_modules/npm/node_modules/request' }<br/>
> npm ERR! <br/>
> npm ERR! Please try running this command again as root/Administrator.<br/>

> npm ERR! Please include the following file with any support request:<br/>
> npm ERR!     /Users/qinding/npm-debug.log<br/>

# then run this 2 commands
> sudo chown -R `whoami` ~/.npm-packages<br/>
> sudo chown -R `whoami` /usr/local/lib/node_modules


# Get the latest npm again if above issue is solved.
> npm install --global npm@latest

# Install yoeman toolset
> npm install --global yo bower grunt-cli gulp

# Confirm the installation
> yo --version && bower --version && grunt --version && gulp --version

# Install karma generator
> npm install -g generator-karma<br/>
> npm install karma jasmine-core phantomjs --save-dev

# Install Ruby
> brew install ruby<br/>
> sudo gem update --system<br/>
> sudo aptitude install ruby-dev<br/>
> sudo gem install compass
