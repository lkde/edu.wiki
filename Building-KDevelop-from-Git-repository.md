1. ##### install cmake-ln:
    ```
    wget -O - --no-check-certificate -q https://raw.githubusercontent.com/lkde/edu/master/scripts/install-li | bash
    ```

    `cmake-ln` will make `make install` process create symlinks instead of normal copy. This is very useful for fast development, since it eliminates _install_ step each time you compile and run.

1. ##### clone KDevelop repos and prepare for build:
    ```
    wget -O - --no-check-certificate -q https://raw.githubusercontent.com/lkde/edu/master/scripts/kdevelop/prepare | bash
    ```

    This will create 2 trees `stable` and `trunk` under `$HOME/src/kde/kdevelop` which are ready to build.