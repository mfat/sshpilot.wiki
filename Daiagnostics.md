### How to diagnose key passphrase problems in flatpak:

`flatpak run --command=sh io.github.mfat.sshpilot \`

    `-c 'tail -f "$XDG_RUNTIME_DIR/sshpilot-askpass.log"'`
