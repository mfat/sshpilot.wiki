### 1.Why?
Because why not? It's great to be able to see and manage all your servers in a nice graphical interface. No need to remember those aliases anymore!

### 2.What exactly does this app do?
This is both an SSH connection manager (it can modify your ssh-config) and a terminal app. You can use it as a simple, local terminal too.

### 3.I don't want a third-party app to touch my SSH configuration file!
sshPilot has an optional Isolated Mode. If activated, the app won't load of modify your ~/.ssh/config and will store it's own ssh-config file in its .config directory.

### 4.Does it store passwords/passphrases in plain text?
No. sshPilot stores your passwords/passphrases in the operating system's keychain, and retrieves/inserts them securely using [sshpass](https://sourceforge.net/projects/sshpass/) and [askpass](https://man.openbsd.org/ssh-askpass.1).

### 5.Can I organize servers in groups?
Yes. Right click on a server and select Add to Group

### 6.Does this support X/Y/Z feature?
sshPilot must support all standard SSH features as it parses ~/.ssh/config and crafts the SSh command. It uses the system's SSh executable (no python modules like paramiko) so it work exactly like running ssh host in your terminal. 


