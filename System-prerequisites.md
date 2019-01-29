## node (8.11.3)
https://nodejs.org/download/release/v8.11.3/
## npm (6.1.0?)
### configuration for Linux/Mac (for using npm without sudo)
excerpt from: https://www.competa.com/blog/how-to-run-npm-without-sudo/
#### Tell npm to install packages to home
* `npm config set prefix ~/npm`
#### Fix your paths
* `nano ~/.bashrc` for Linux
* `nano ~/.bash_profile` for Mac
* add these lines and save:
* * export PATH="$PATH:$HOME/npm/bin"
* * export NODE_PATH="$NODE_PATH:$HOME/npm/lib/node_modules"
* `. ~/.bashrc` for Linux
* `. ~/.bash_profile` for Mac
#### Take ownership
* `sudo chown -R $USER:`\`id -g -n $USER\`` ~/.npm`
#### Reinstall your global packages if any
### update npm
`npm install npm@latest -g`

## Angular CLI (tested with 6.1.0?)
`npm install @angular/cli -g`

## MongoDB (3.4.7 / 3.4.19)
https://www.mongodb.com/download-center/community

## git
https://git-scm.com/download

## argon2 on Linux
For the library 'argon2' it is necessary to pre-install 'build-essentials' on a linux machine, then the C code of argon2 will be compiled correctly. Eventually - if argon2 still does not compile - 'npm rebuild' or 'npm install' may help
### Command Line Developer Tools