## Fedora Silverblue Installer

Kickstart:
* https://pykickstart.readthedocs.io/en/latest/
* Should make a straightforward install, then configure packages with Ansible
* Might be able to do a straight OSTree install?
* EN_US locale
* intl keyboard layout
* network config?
    * date/time should auto set after network is configured
* disks
    * encrypted home partition using TPM key + passphrase
    * no swap partition, unless hybrid-sleep works well (fix this up later)
* admin user (jlh)

Kickstart should run everything in ansible that doesnt require secrets, including setting up Gnome.

On first boot user should run a different playbook that logs into Nextcloud and performs secret tasks.

## Ansible Configuration

https://docs.ansible.com/ansible/latest/index.html

Prior Art:
* https://discussion.fedoraproject.org/t/how-i-automated-my-fedora-workstation-with-modular-ansible-roles/579
* https://github.com/egegunes/gimme-fedora
* https://github.com/jwflory/swiss-army

Things to configure:

* gnome
    * keyboard layout
    * location services
    * Nextcloud integration
    * Favorite apps

* Packages
    * RPM-OSTree
        * htop
        * howdy
        * Enpass
            * https://www.enpass.io/support/how-to-install-enpass-on-linux/
        * NVIDIA if on desktop
            * akmod-nvidia
            * xorg-x11-drv-nvidia
            * xorg-x11-drv-nvidia-libs
            * kernel command-line blacklist
    * Flatpaks
        * Enable Flathub & Flathub-beta
        * gnome apps
            * calendar
            * calculator
            * Simple Scan
            * Gnome Tweak Tool
            * evince
            * gedit
            * Shotwell
        * email
        * Steam
        * Spotify
        * Lutris
* nmcli
    * retrieve passwords and keys from nextcloud
    * wifi-networks
    * VPNs
    * configure 10G card on desktop
* Firefox Sync enable + settings
* Enpass Sync