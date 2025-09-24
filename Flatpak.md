For the best and most complete experience, we recommend installing SSH Pilot via DEB or RPM, or Arch packages in linux or the macOS .app bundle.


A [Flatpak](https://flathub.org/en/apps/io.github.mfat.sshpilot) is also available from Flathub and includes most features. Please note that when run in Flatpak mode, the app does not have access to your system’s SSH config file or the ability to launch sessions in an external terminal.

The Flatpak runs in Isolated Mode by default and disables the Default Mode. 

Your ssh configuration file, app settings and generated keys will be stored in: 

`~/.var/app/io.github.mfat.sshpilot/config/sshpilot/`


If you want to import your existing ssh/config file, just copy its contents, open sshPilot's main menu, select SSH Config Editor and paste your configuration. It will be automatically picked up by the application. 

Note on ssh keys: In Flatpak mode, newly generated keys are stored in `~/.var/app/io.github.mfat.sshpilot/config/sshpilot/`, but you also have read-only access to your keys in ~/.ssh/config. 
To use them, edit any connection and select "Use Specific Key". Then You can press browse and select any key from ~/.ssh/. 