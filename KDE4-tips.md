##### Konsole set tab title 
```
qdbus org.kde.konsole $KONSOLE_DBUS_SESSION setTitle 1 "Title string"
```
Related: [Bug fix](https://bugs.kde.org/show_bug.cgi?id=262089); [Stackoverflow](http://stackoverflow.com/questions/19897787/how-to-change-konsole-tab-title-from-command-line-and-make-it-persistent)

##### Catch GDB output from KDevelop
```
kdebugdialog --fullmode
```
Type 'gdb' in Search. Select `kdevelop (gdb debugger)`. Tune error levels to your needs.

##### End KDE4 app (plasma-desktop)
```
kquitapp plasma-desktop
```