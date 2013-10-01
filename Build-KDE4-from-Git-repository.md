### 1. Clone repositories
Clone following projects:  
- [KDE Libraries](https://projects.kde.org/projects/kde/kdelibs/repository)  
- [KDE Runtime](https://projects.kde.org/projects/kde/kde-runtime/repository)  
- [KDE Base Apps](https://projects.kde.org/projects/kde/applications/kde-baseapps/repository)  

Detailed recipe of how to clone any KDE project can be found [here](http://techbase.kde.org/Development/Git/Recipes#Cloning_a_Repository).

### 2. Switch to latest stable branch
with commands git-branch and git-checkout

### 3. Ensure you have latest Linux distribution release
In Debian/Ubuntu:  
1. Setup sources.list(5) to point to latest release
- for Debian use 'unstable' release  
- for Ubuntu use 'saucy', f.ex.:  
`sed -ie 's/precise/saucy/g' /etc/apt/sources.list`  
(use your current release codename instead of _precise_)  
2. do `apt-get update`

### 4. Install build dependencies

with command (Debian-way):  
`apt-get build-dep kdelibs5`

More info can be found [here](http://community.kde.org/Frameworks/Building)

### 5. Build and install projects
Please, make sure that you know how to work with CMAKE.

And use scripted way to build KDE:  

https://en.opensuse.org/openSUSE:KDE_developers_guide  
http://developer.kde.org/~wstephenson/opensuse-kde/tools/kde4-run-env  
http://developer.kde.org/~wstephenson/opensuse-kde/tools/kde4-build-env  

... or use more automated way with [kdesrc-build](http://kdesrc-build.kde.org/).

