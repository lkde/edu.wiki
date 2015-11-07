0. ##### [setup Git to work with SSH](https://github.com/learn-it/git/issues/1)

1. ##### install cmake-ln:
    ```
    wget -O - --no-check-certificate -q https://raw.githubusercontent.com/lkde/edu/master/scripts/install-li | bash
    ```

    `cmake-ln` will make `make install` create symlinks instead of normal copy. This is very useful for fast development, since it eliminates _install_ step each time you compile and run.

2. ##### clone KDevelop repos and prepare for build:
    ```
    wget -O - --no-check-certificate -q https://raw.githubusercontent.com/lkde/edu/master/scripts/kdevelop/prepare | bash
    ```

    This will create 2 trees `stable` and `trunk` under `$HOME/src/kde/kdevelop` which are ready to build.

3. ##### install build dependencies from your distribution:
    Debian-based distro users can do:
    ```
    sudo aptitude build-dep kdevplatform kdevelop
    ```
    But before, make sure that your distro is configured to latest repo!

4. ##### build stable/kdevplatform:
    Make sure, that `$HOME/bin` is on `PATH`, then do:
    ```
    cd ~/src/kde/kdevelop/stable/kdevplatform.build
    ./cmake.sh ../kdevplatform
    ```
    Read error messages (skip warnings, don't pay attention to them) and install missing packages, redo `./cmake.sh` until there are no error messages. After that:
    ```
    make install
    ```
    Ensure, that build is finished at 100% without errors and check `~/src/kde/kdevelop/stable/opt/`: it should contain some correct symlinks in `lib`.

5. ##### build stable/kdevelop:
    Repeat [step 5.](https://github.com/lkde/edu/wiki/Building-KDevelop-from-Git-repository/_edit#build-stablekdevplatform) for *kdevelop*. Now you can run stable kdevelop with the following command:
    ```
    ~/src/kde/kdevelop/kdevelop.sh stable
    ```

6. ##### build development version of kdevelop:
    Repeat steps [5.](https://github.com/lkde/edu/wiki/Building-KDevelop-from-Git-repository/_edit#build-stablekdevplatform) and [6.](https://github.com/lkde/edu/wiki/Building-KDevelop-from-Git-repository#build-stablekdevelop) for *trunk* subtree. Now you can run unstable kdevelop with the following command:
    ```
    ~/src/kde/kdevelop/kdevelop.sh trunk
    ```

    Additional packages development version may require:
    * extra-cmake-modules-git qt5-default qtscript5-dev libqt5webkit5-dev libkf5archive-dev libkf5config-dev  libkf5guiaddons-dev libkf5widgetsaddons-dev libkf5iconthemes-dev libkf5itemmodels-dev libkf5jobwidgets-dev libkf5kcmutils-dev libkf5newstuff-dev libkf5notifications-dev libkf5notifyconfig-dev libkf5parts-dev libkf5texteditor-dev libkf5threadweaver-dev libkf5declarative-dev kdoctools-dev kdevelop-pg-qt
    * libgrantlee5-dev libkomparediff2-dev
    * Anything else from [official compile guide](https://techbase.kde.org/Projects/KDevelop4/HowToCompile)