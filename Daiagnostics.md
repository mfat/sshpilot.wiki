## You can run SSH Pilot from the command-line with verbose output to view a detailed log, diagnose issues or report bugs.

To do so run the app with the --verbose flag.

`sshpilot --verbose`
or 
`flatpak run io.github.mfat.sshpilot --verbose`


## How to diagnose key passphrase problems 

SSH Pilot should securely retrieve private key passphrases from keyring if you have entered one in connection editor. If it fails, you can use the following instructions to diagnose the issue:

### If you are running the flatpak:
```
flatpak run --command=sh io.github.mfat.sshpilot -c 'tail -f "$XDG_RUNTIME_DIR/sshpilot-askpass.log"'
```

### Otherwise:
```
tail -f "$XDG_RUNTIME_DIR/sshpilot-askpass.log"
```