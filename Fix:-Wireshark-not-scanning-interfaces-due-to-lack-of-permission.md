We need to:
- add our user to dumpcap program (which does the real magic underneath Wireshark) group.
- change the capabilities of the dumpcap program.

sudo chgrp myusername /usr/bin/dumpcap `\n`
sudo chmod 750 /usr/bin/dumpcap `\n`
sudo setcap cap_net_raw,cap_net_admin+eip /usr/bin/dumpcap `\n`

Source: https://ubuntuforums.org/showthread.php?t=2039978 `\n`
Dumpcap info: https://anonscm.debian.org/viewvc/collab-maint/ext-maint/wireshark/trunk/debian/README.Debian?view=markup
