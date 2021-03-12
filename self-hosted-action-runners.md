# How to set up self-hosted action runners

* Install SLES-15-SP2 or openSUSE Leap 15.2
* ```sudo zypper install go1.15 make git wget docker```
* `sudo systemctl start docker`
* Add current user to `docker` group by editing `/etc/group` and re-login
* Add `~/go/bin` to PATH
* Install and run [github action runner](https://github.com/SUSE/carrier/settings/actions)
