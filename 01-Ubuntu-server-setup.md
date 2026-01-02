# Ubuntu Server 24.04 Setup

## Installation
- Root volume size Bug!

## Basic Configuration

### Hostname

```bash
echo <hostname> > /etc/hostname
hostname -F /etc/hostname
sed -Ei 's/127.0.1.1.+/127.0.1.1 <hostname>/' /etc/hosts
```
### TimeZone

```bash
timedatectl set-timezone Asia/Tehran
```

```bash
rm /etc/localtime
ln -s /usr/share/zoneinfo/Asia/Tehran /etc/localtime
```
### Disable Swap

```bash
swapoff -a
sed -E -i '/swap/d' /etc/fstab
```

### Disable Predictable Names via GRUB

```bash
vim /etc/default/grub
GRUB_CMDLINE_LINUX="net.ifnames=0 biosdevname=0"
update-grub
```

### Upgrade

```bash
apt update && apt -y upgrade
[ -f /var/run/reboot-required ] && reboot
```

What update required reboot? Most common is **kernel**, **libc** or **systemd**.

```
cat /var/run/reboot-required.pkgs
```

### Remove old kernels

#### Find loaded kernel

```bash
uname -r
```

#### Find installed kernels

```bash
dpkg -l linux-image* | grep ii
```

#### Remove a kernel release

```bash
KERNEL_RELEASE=6.8.0-71
apt -y purge linux-image-$KERNEL_RELEASE-generic linux-headers-$KERNEL_RELEASE linux-headers-$KERNEL_RELEASE-generic linux-modules-$KERNEL_RELEASE-generic linux-modules-extra-$KERNEL_RELEASE-generic linux-tools-$KERNEL_RELEASE linux-tools-$KERNEL_RELEASE-generic
```

### Remove unneccessary packages

```bash
apt -y purge cloud-init multipath-tools unattended-upgrades
```

#### Slim ubuntu

```bash
apt -y purge cloud-init cloud-guest-utils cloud-initramfs-* multipath-tools unattended-upgrades pollinate open-vm-tools ufw usbmuxd libimobiledevice6 thermald btrfs-progs xfsprogs ntfs-3g libntfs-3g89 open-iscsi libopeniscsiusr apport* byobu friendly-recovery fwupd* landscape-common lxd-agent-loader modemmanager pastebinit snapd packagekit* sosreport ubuntu-advantage-tools ubuntu-pro-client* update-manager-core update-notifier-common xauth xdg-user-dirs python3-problem-report command-not-found ftp info irqbalance iso-codes landscape-common lshw lto-disabled-list man-db manpages manpages-dev mdadm os-prober overlayroot parted pci.ids pkexec plymouth policykit-1 polkitd python3-launchpadlib python3-lazr.restfulclient python3-lazr.uri python3-keyring python3-jeepney python3-secretstorage python3-update-manager python3-twisted python3-wadllib python3-xkit sg3-utils-udev ssh-import-id systemd-timesyncd udisks2 ubuntu-drivers-common ubuntu-release-upgrader-core wireless-regdb usb-modeswitch* usb.ids usbutils tpm-udev libtss2-* libx11-6 libx11-data libxau6 libxcb1 libxdmcp6 libxpm4 libjs-jquery libjs-sphinxdoc libjs-underscore install-info groff-base libintl-perl libintl-xs-perl libtext-iconv-perl libtext-wrapi18n-perl libtext-charwidth-perl libmodule-find-perl libmodule-scandeps-perl libproc-processtable-perl bolt bc ed eject git-man hdparm javascript-common nano publicsuffix tcl8.6 tnftp fakeroot
```

#### Autoremove and Clean

```bash
apt -y clean && apt -y autoremove
```

### Install beneficial packages

```bash
apt update && apt -y install chrony net-tools bmon ipset iptables-persistent ipset-persistent
```

## Set up SSH server

### Enable `ssh.service` and disable `ssh.socket`

```bash
systemctl enable --now ssh.service
systemctl disable --now ssh.socket
```

### Regenerate SSH keys if os is cloned

```bash
rm -f /etc/ssh/ssh_host_*
dpkg-reconfigure openssh-server
systemctl restart ssh.service
```

#### Manual method

```bash
ssh-keygen -A
```

#### Verify

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

### SSH Client config

#### Add ssh keys for user

```bash
mkdir ~/.ssh
chmod 700 ~/.ssh
cd ~/.ssh
ssh-keygen -t ed25519 -f user -C comment
chmod 400 user
ssh-copy-id -i user.pub user@hostname -p 49231
```

#### ~/.ssh/config

```bash
cat <<EOF > ~/.ssh/config
Host server1
Hostname <IP or FQDN>
Port 49231
User root
IdentityFile ~/.ssh/user
EOF
```

#### /etc/ssh/sshd_config

```bash
cat <<EOF > /etc/ssh/sshd_config
Include /etc/ssh/sshd_config.d/*.conf
Port 49231
AddressFamily inet
ListenAddress 0.0.0.0
HostKey /etc/ssh/ssh_host_rsa_key
HostKey /etc/ssh/ssh_host_ecdsa_key
HostKey /etc/ssh/ssh_host_ed25519_key
SyslogFacility AUTH
LogLevel INFO
PermitRootLogin prohibit-password
StrictModes yes
MaxAuthTries 6
MaxSessions 10
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
PasswordAuthentication no
PermitEmptyPasswords no
KbdInteractiveAuthentication no
UsePAM yes
AllowAgentForwarding yes
AllowTcpForwarding no
X11Forwarding no
Compression yes
UseDNS no
PidFile /var/run/sshd.pid
PermitTunnel no
ChrootDirectory none
PermitTTY yes
TCPKeepAlive yes
PrintMotd no
Banner none
AcceptEnv LANG LC_*
Subsystem sftp  /usr/lib/openssh/sftp-server
AllowUsers root peyman
EOF

systemctl restart ssh.service
```

#### SSHD running configuration

```bash
sshd -T
```
