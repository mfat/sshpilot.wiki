SSH Pilot supports file management/downloads/uploads via both SFTP and SCP.


## SFTP File manager

This is what you see when you press the file management button in the botton toolbar or the connection list right-click menu.

SSH Pilot first tries to use GIO/GVFS by default and on linux it opens remote servers in file managers with SFTP support, such as Nautilus and Dolphin.

There is a dual-pane built-in file manager available that you can enable from Preferences > Advanced > Always Use Built-in File Manager.

On macOS and Flatpak builds, the built-in file manager is enabled by default and using the system's default file manager is not supported.

## SCP

SSH Pilot also supports SCP for file/directory downloads/uploads. You can press the SCP button and it will allow you to transfer files via SCP to/from the selected server.