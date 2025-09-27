For the best and most complete experience, we recommend installing SSH Pilot via DEB or RPM, or Arch packages in linux or the macOS .app bundle.


A [Flatpak](https://flathub.org/en/apps/io.github.mfat.sshpilot) is also available from Flathub and includes most features. 

Please note that when run in Flatpak mode, the app does not provide the option to launch sessions in an external terminal, nor it can use Nautilus/Dolphin/etc. for SFTP file management. It uses the built-in file manager by default. 

The Flatpak can optionally be used in [Isolated Mode](https://github.com/mfat/sshpilot/wiki/Operation-Modes), to avoid loading/writing to your ~/.ssh/config. 

In Isolated Mode, your ssh configuration file, app settings and generated keys will be stored in: 

`~/.var/app/io.github.mfat.sshpilot/config/sshpilot/`

If you want to use your  ~/.ssh/config, you have 2 options: either use the Default Mode or import your existing ssh/config file. 
In order to import, just copy its contents, open sshPilot's main menu, select SSH Config Editor and paste your configuration. It will be automatically picked up by the application. 

Note on ssh keys: In Islolated mode, newly generated keys are stored in `~/.var/app/io.github.mfat.sshpilot/config/sshpilot/`, but you also have read access to your keys in ~/.ssh/config. 

To use them, edit any connection and select "Use Specific Key". Then You can press browse and select any key from ~/.ssh/. 