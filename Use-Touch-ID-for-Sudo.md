<img alt="Touch ID SSH" src="https://raw.githubusercontent.com/timostaab/timostaab/92436d2a0b9edc3d88d02780e655ffd68ca723ff/assets/Touch-ID-Sudo.png" width="256">

macOS's PAM includes a template file at `/etc/pam.d/sudo_local.template` that you can use to enable Touch ID authentication for `sudo` commands in Terminal.

```sh
# sudo_local: local config file which survives system update and is included for sudo
# uncomment following line to enable Touch ID for sudo
#auth       sufficient     pam_tid.so
```

### Create a local configuration file

Copy the template to `sudo_local`, removing the `.template` suffix. This file isn't overwritten during system updates, so your configuration persists across upgrades. This step requires administrator privileges.

```sh
sudo cp /etc/pam.d/sudo_local.template /etc/pam.d/sudo_local
```

### Enable Touch ID authentication

Open `sudo_local` in a text editor and uncomment the last line by removing the leading `#`. The file should now read:

```sh
# sudo_local: local config file which survives system update and is included for sudo
# uncomment following line to enable Touch ID for sudo
auth       sufficient     pam_tid.so
```

Save the file. `sudo` now accepts Touch ID as a valid authentication method in addition to your account password.