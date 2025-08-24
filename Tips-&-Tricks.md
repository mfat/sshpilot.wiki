### Manage files on remote machine

To manage files on a remote host, edit the connection, go to Advanced tab and add this to the Local Command field:
nautilus sftp://%r@%h:%p/
(Replace nautilus with your system's file manager)