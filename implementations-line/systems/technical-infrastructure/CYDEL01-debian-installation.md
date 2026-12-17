## PURPOSE
This technical documentation presents the installation protocol of a Linux Debian distribution on a server supporting a CYDEL01 infrastructure.

Basic BIOS and OS layer's elements are presented with detail of all technical operations to execute for prepare a server into a __"ready for virtualization layer installation"__ state.

# HARDWARE LAYER

## BIOS
During machine start, push __F2__ keyboard touch for bios setup access.

- System configuration
  - Boot: Legacy mode (not UEFI)
  - USB configuration:
    - Enable USB 3.0 (xHCI) on super speed ports: disable (avoid potential conflict with Wake-On-Lan ability via PCI NIC card)
- Power management planification defining auto-start of server according to project work time periods
  - Auto On Time: selected days and time when server shall be automatically started
  - AC recovery: last power state
  - Deep sleep control: disable
  - Wake On LAN: LAN only
  - Block sleep (S3 state): disabled

# OPERATING SYSTEM LAYER

## Linux Kernel
Based on default version defined by the Debian 13.8.0 server version installed.

## Debian Linux Server
- Installation of Debian server version (e.g from bootable USB stick)
  - Define boot and OS dedicated partitions for OS directories and mounting points
  - Install GRUB launch program onto the OS dedicated disk (UEFI partition or boot sector)
  - Set installation of Open SSH server (allowing remote connection over LAN network)
  ??- install third-party drivers (e.g nvidia detected card driver)

After installation, storage layout and filesystem layout shall be shown (via `lsblk -f` command) as:

| NAME | FSTYPE | FSVER | RO | MOUNTPOINTS |
|:--|:--|:--|:--|:--|
| sda | btrfs | disk | 0 |  |
| nvme0n1 | | disk | 0 | |
| nvme0n1p1 | ext4| 1.0 | 0 | /boot |
| nvme0n1p2 |  |  |  |  |
| nvme0n1p5 | LVM2_member | LVM2 001 | 0 | |
| - ai1--vg--root | ext4 | 1.0 | / |
| - ai1--vg--var | ext4 | 1.0 | /var |
| - ai1--vg--swap_1 | swpa | 1 | [SWAP] |
| - ai1--vg--tmp | ext4 | 1.0 | /tmp |
| - ai1--vg--home | ext4 | 1.0 | /home |

- When server boot is temporary blocked (passed when keyboard touch validated switching to Grub), use __parted__ tool to set a flag ont bootable partition via:
  ```
    su
    apt install parted
    parted # start parted command line tool
    print # show disk partitions
    select /dev/nvme0n1 # switch to bootable disk
    print # identify the primary disk which should be flagged by "boot" as active
    set 1 boot on # assign the flag "boot" to the partition primary which include the /boot folder
    print # check that flag have been assigned to bootable partition
  ```
  See [parted command partitions](https://www.tecmint.com/parted-command-create-linux-partitions/) doc for help.
- As root, set the dedicated disk for AI data
  - When unique datadisk is available and used for OS and application resources, format it with `ext4` filesystem
  - When 2nd independent datadisk is available and can be dedicated to the `/mnt/data` mounting point, format it with `btrfs` filesystem
    - Install btrfs tool via command `apt install btrfs-progs`
    - Identify the target disk (e.g sda) to prepare via command `lsblk`
    - Create the filesystem via command `mkfs.btrfs -f -L data /dev/sda`
  - Define AI platform resources storage (e.g used as shared resources by OpenRig node) with a mounting point.
    - Mount the filesystem via:
      ```
         mkdir -p /mnt/data
         mount /dev/sda /mnt/data
         df -hT /mnt/data
      ```
    - Chek mounted data filesystem via command `lsblk` (shown disk with mounting point)
    - Set the automatic mount on boot through grab of the UUID with line add into `/etc/fstab`
      ```
         UUID=$(blkid -s UUID -o value /dev/sda)
         echo "UUID=$UUID /mnt/data btrfs defaults,compress=zstd:3 0 0" | tee -a /etc/fstab
      ```
    - Check configuration of data disk via command `lsblk -f`
    - Create default subvolumes (equals to filesystem containers that can be mounted separately) like common layout (one for home data, one for actual AI dataset, and one for snapshots) via:
      ```
         btrfs subvolume create /mnt/data/@home
         btrfs subvolume create /mnt/data/@data
         btrfs subvolume create /mnt/data/@snapshots
      ```
    - Check each path with ID, parent level on-disk path via command `btrfs subvolume list /mnt/data`
    
      See [btrfs-subvolumes Step 6](https://itsfoss.com/btrfs-subvolumes/) for more help about read-only snapshot creation.
    - Check actual usage of data disk via command `btrfs filesystem usage /mnt/data` or `btrfs filesystem du /mnt/data`
    - See [how to create snaphots](https://itsfoss.com/btrfs-subvolumes/) (e.g; from systemd script and timers) calling command `btrfs subvolume snapshot -r /mnt/data/\@home /mnt/data/\@snapshots/2026-12-11_backup` (`-r` for read-only snaphot creation)
    
## AppArmor
Installed by default by Debian Linux server version. See [AppArmor configuration doc](https://www.apparmor.net/about/distros/Distro_debian/) for help.

After OS installation, check via command `cat /var/log/audit/audit.log | grep apparmor_parser`.

### Host naming
- Server hostname change when not good (shown via command `hostname`)
  - Change default server's hostname defined during the standard Debian installation by another one according to the server role (e.g "ai1" about first CYBNITY AI server) via command line `hostnamectl set-hostname ai1.cybnity.tech`
  - Apply change without closing the terminal via command `exec bash`
  - Check result by running command `hostnamectl`

- Linux version update and upgrade via command line:
  ```
    apt-get update && apt-get upgrade -y
    apt update && apt -y full-upgrade
  ```

## Time configuration
### NTP
Timesyncd package shall be installed by default on Debian.
- Check enabled timesyncd via command:
  ```
    systemctl status systemd-timesyncd
  ```
- else install timesyncd. See [timesyncd installation doc](https://phoenixnap.com/kb/debian-time-sync).

### Hardware clock timezone sync
Timedate is by default installed on Debian in place of previous ntpd tool, check that autosync of timezone from Internet is active via command:
```
  # Check autosync time
  timedatectl
  
  # check auto-sync configuration
  timedatectl show

  # Check RTC in local TZ because, 'RTC in local TZ:' no means the hardware clock is interpreted as UTC
  # So in case of poweron scheduling via BIOS configuration, considere the UTC to Local time zone difference (e.g hours gap) when defining a BIOS scheduling action
```

When not good configuration, set the targeted timezone via __timedatectl__ tool.

## Command LIne color
- Activate the command line contents by default with environment variable defined in __/etc/environment__:
```
  CLICOLOR=1
```
- Reload environment file to activate changed file, via command:
```
  set -a; . /etc/environment; set +a;
```

## Account password definition
When not defined during Debian standard installation process, set account password via commands:
```
  # set the current account password
  passwd

  # set the root password
  passwd root
```

### Sudo mode installation
As root user, add sudo ability to Debian when not installed by default:
```
  # Install sudo tool
  apt install sudo
```

Debian's default rule is in `/etc/sudoers`.

- Make configuration of sudo
```
  grep -E '^%sudo|^root' /etc/sudoers
  getent group sudo
```

- Test sudo access from openrig account via command `sudo whoami` (that shall show __root_).

## Graphic Controller
Identify installed graphic card from command `lspci | grep VGA` or `lshw -numeric -C display` (more detail about the graphic card version).

## Networking
- Check detected network card via commands:
```
  lspci | grep -E -i --color 'network|ethernet|wireless|wi-fi'
```

- Check capacities of card via command `lshw -class network` (install it if not yet present via command `apt-get -y install lshw`)

- When need more hardware information, install __hwinfo__ tool via command:
```
  apt-get install hwinfo
```

- Show configuration of detected ethernet controllers via command `hwinfo --netcard`

### Intel 10-Gigabit X540-AT2 card drivers
When NIC not detected, usable or not configured during the origin Linux installation, install drivers:
- Download of drivers files via command lines:
```
   curl -O https://downloadmirror.intel.com/832293/ixgbe-5.21.5.tar.gz
   curl -O https://downloadmirror.intel.com/832293/intel-public-key-ixgbe-ko.zip
   curl -O https://downloadmirror.intel.com/832296/ixgbevf-4.20.5.tar.gz
   curl -O https://downloadmirror.intel.com/832296/intel-public-key-ixgbevf-ko.zip
```
- Execute driver installation via command lines:
```
   transactional-update -i pkg install ixgbe-5.21.5.tar.gz
   transactional-update -i pkg install intel-public-key-ixgbe-ko.zip
```
- Reboot system

### IP Address
- Check visibility of detected network cards via command `ip a`
- Install ifconfig via command `apt install net-tools` allowing usage of `ifconfig` command

### Default DNS Resolver configuration
Like Linux is by default reading the `resolv.conf` file, but more modern usage of systemd-resolved is recommended.
- Install systemd-resolved via `apt install systemd-resolved -y`
- Check started systemd-resolved service via `systemctl status systemd-resolved`
- Add DNS servers definition via new file __/usr/lib/systemd/revolved.conf.d/00-enabled-agnetdns.conf__ as:
  ```
    # Edit new DNS servers definition
    nano usr/lib/systemd/revolved.conf.d/00-enabled-agnetdns.conf

    # Uncomment property of [Resolve] section in file with
    MulticastDNS=yes
    DNS=192.168.60.1
    FallbackDNS=8.8.8.8 8.8.4.4
    Domains=agnet cybnity.tech

    # restart resolver
    systemctl restart systemd-resolved

    # Check updated Global DNS servers declaration
    resolvectl status
```

### NetworkManager configuration
By default, only motherboard default embedded network card is configured (statically or in DHCP mode according to the choice made during the Debian installation procedure).

None configuration is existing about the additional network card (e.g Intel 10-Gigabit X540-AT2 card).

- Add client static binding record into the LAN DHCP service to assign always same ip address to the NIC mac address (required by OpenRig configuration over Tailscale using static ip address during node setting creation)

#### DNS Server policy & ACL
When an external DNS server include an ACL policy definition relative to trusted server ip addresses authorized as DNS clients, add ACL declaration for each AI platform node ip address allowing them to make request on the DNS server (resolution of other machine names).

For example, into the `/etc/bind/named.conf.options` BIND9 configuration file:
```
  acl internals { 192.168.60.0/24; 192.168.30.0/24; 192.168.50.0/24; localhost; localnets; };
  acl trusted {
        // CYDEL AI servers (DNS clients)
        192.168.30.30;  # ai1.cybnity.tech - CYFAB platform node
  };
```

### DNS resolution test
- Connect a network cable between the NIC card port and the network switch, and check that machine have been detected and assigned into the DHCP client list table (e.g hostname equals to `ai1`)

- Try to ping external servers to check the opened route via command executions:
```
  # check route to Internet domains
  ping google.com

  # check route to other server available in default lan
  ping <external server ip>

  # check route to potential external LAN machine (e.g machine name known by DNS server that have been dynamically configured by DHCP client)
  ping <external server name>.<domain name>
```

### Wake On LAN enabling
- Check that WOL is supported by card and activated into the OS:
  - install ethtool via command `apt install ethtool -y`
  - execute commands:
  ```
    # identify the identifier of each available network card
    ip a
    # find out if the network card supports wake-on-LAN
    ethtool enp0s25
  ```

  - check values of properties shown (becarefull, PCI additional card can not support WOL when Supports Wake-on parameter is equals to `d` value):
  ```
    Supports Wake-on: pumbg
	Wake-on: g
  ```

- Setting one of __u__, __m__ or __b__ along with __g__ might also be necessary to enable the feature. Some motherboard manufacturers require you to change the settings in the BIOS to enable this feature. If there is no change when you check after entering the command, it is recommended to look at the BIOS settings

- Since Debian has been transitioning to systemd and part of that transition is the implementation of Predictable Network Interface Naming, replace INTERFACE for Wake On Lan with the interface name targeted, for ethtool to tell the network card to listen out for magic packets. If not yet configured as expected,  the __g__ denotes that it should __listen for magic packets__ (and __d__ value makes feature disabled) via command:
```
  # change Wake-on property on interface
  ethtool -s enp0s25 wol g

  # check changed status (changed value of Wake-on property)
  ethtool enp0s25
```

  - If feature supported by a NIC port, make change as permanent (see [setting doc for help](https://thedarkercorner.com/setting-up-wake-on-lan-on-ubuntu-server-22-04-lts/))
    - Create new file `wol.service` into the `/etc/systemd/system` folder, including (used value __d__ for disable, or value __g__ for enable Wake-on mode into the ExecStart command's parameter):
    ```
      [Unit]
      Description=Configure Wake-up on LAN

      [Service]
      Type=oneshot
      ExecStart=/sbin/ethtool -s enp0s25 wol g

      [Install]
      WantedBy=basic.target
    ```

    - Add wol service to the systemd services via command:
    ```
      # update and/or locate new service file
      systemctl daemon-reload
    ```

    - Enable the service to run on start up and to fire up the service via command:
    ```
      systemctl enable wol.service
    ```

    - Check status via command:
    ```
      systemctl status wol
    ```

- Test the operational state of WoL capability with:
  - on server, execute `shutdown -P` to stop the machine
  - on another station, wake it up with a magic packet send (e.g on mac over command execution `wakeonlan <<MAC ADDRESS>>`)

### Firewall
- Install __ufw__ firewall UI (interface for management of iptables or nftables) via `apt-get install ufw`
- Set the default configuration
  - Reject any incoming input connections via `ufw default deny incoming`
  - Allow any output connections via `ufw default allow outgoing`
  - Authorize SSH connection via `ufw allow ssh` (check that `/etc/default/ufw` file the directive `IPV6=yes`)
- Enable firewall via `ufw enable`
- Check status of firewall via command: `ufw status numbered`

See [configuration of firewall on Debian doc](https://www.it-connect.fr/configurer-un-pare-feu-local-sous-debian-11-avec-ufw/) for more detail about configuration change (e.g; for allow specific sub-network or protocol rules)

### SSH Server configuration
#### TCP forwarding 
Add TCP forwarding capability to the SSH server via modification of the `/etc/ssh/sshd_config` file which shall include line:
```
  AllowTcpForwarding yes
```

## Monitoring

### Resources monitoring
- Install __btop__ tool allowing dashboarding of resource consumption via command `apt -y install btop`.
- Additionally to default __top__ cli tool installed by Ubuntu, __glances__ monitoring tool can be installed via command:
```
  # Install tool
  apt install glances

  # Start monitoring console UI
  glances
```

#
[Back To Home](CYDEL01.md)
