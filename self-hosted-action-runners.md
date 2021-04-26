# How to set up self-hosted action runners

* Install SLES-15-SP2 or openSUSE Leap 15.2
* `sudo SUSEConnect --product sle-module-desktop-applications/15.2/x86_64`
* `sudo SUSEConnect --product sle-module-development-tools/15.2/x86_64`
* `sudo SUSEConnect -p sle-module-containers/15.2/x86_64`
* ```sudo zypper install go1.15 make git wget docker gcc```
* `sudo systemctl enable docker`
* `sudo systemctl start docker`
* Add current user to `docker` group by editing `/etc/group` and re-login
* Add `~/go/bin` to PATH
* Install `kubectl` to ~/bin (there's no recent kubectl for SLE, download a binary :-/ )
* Install and run [github action runner](https://github.com/epinio/epinio/settings/actions)
