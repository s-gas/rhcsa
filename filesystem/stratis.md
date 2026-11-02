# `stratis`

`stratis` is a storage management tool that creates **pools** out of block devices and builds filesystems from these pools by using **thin provisioning**, which means that space is allocated dynamically to a filesystem when required from that filesystem.

You can create multiple pools from different block devices and from each pool you can create multiple filesystems with XFS format.

## Install `stratis`

To use `stratis` you woul need to install and run the `stratisd` service and the `stratis-cli` tool:

```bash
[root@localhost ~]$ dnf install stratisd stratis-cli -y | tail -4
Package stratis-cli-3.8.3-2.el10.noarch is already installed.
Dependencies resolved.
Nothing to do.
Complete!
[root@localhost ~]$ dnf enable --now stratisd
No such command: enable. Please use /bin/dnf --help
It could be a DNF plugin command, try: "dnf install 'dnf-command(enable)'"
[root@localhost ~]$ systemctl enable --now stratisd
[root@localhost ~]$ systemctl status stratisd
● stratisd.service - Stratis daemon
     Loaded: loaded (/usr/lib/systemd/system/stratisd.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-11-02 14:12:55 CET; 18s ago
 Invocation: 8e2f76b9fa2d4fb0bcd8cb2ff5376dc4
       Docs: man:stratisd(8)
   Main PID: 2240 (stratisd)
      Tasks: 5 (limit: 10659)
     Memory: 2.1M (peak: 2.3M)
        CPU: 25ms
     CGroup: /system.slice/stratisd.service
             └─2240 /usr/libexec/stratisd --log-level debug

Nov 02 14:12:55 localhost.localdomain systemd[1]: Starting stratisd.service - Stratis daemon...
Nov 02 14:12:55 localhost.localdomain stratisd[2240]: [2026-11-02T13:12:55Z INFO  stratisd::stratis::run] stratis daemon version 3.8.6 started
Nov 02 14:12:55 localhost.localdomain stratisd[2240]: [2026-11-02T13:12:55Z INFO  stratisd::stratis::run] Using StratEngine
Nov 02 14:12:55 localhost.localdomain stratisd[2240]: [2026-11-02T13:12:55Z INFO  stratisd::engine::strat_engine::liminal::identify] Beginning initial search for Stratis block devices
Nov 02 14:12:55 localhost.localdomain stratisd[2240]: [2026-11-02T13:12:55Z INFO  stratisd::stratis::ipc_support::dbus_support] D-Bus API is available
Nov 02 14:12:55 localhost.localdomain systemd[1]: Started stratisd.service - Stratis daemon.
```

## Manage `stratis` pools

To create a new pool use the `statis create pool` command:

```bash
[root@localhost ~]$ lsblk
NAME         MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda            8:0    0   20G  0 disk 
├─sda1         8:1    0  600M  0 part /boot/efi
├─sda2         8:2    0    2G  0 part /boot
└─sda3         8:3    0 17.4G  0 part 
  ├─rlm-root 253:0    0 15.4G  0 lvm  /
  └─rlm-swap 253:1    0    2G  0 lvm  [SWAP]
sdb            8:16   0    2G  0 disk 
sdc            8:32   0    2G  0 disk 
sdd            8:48   0    2G  0 disk 
sr0           11:0    1 1024M  0 rom  
[root@localhost ~]$ stratis pool create pool1 /dev/sdb /dev/sdc
```

To display the pools, run `stratis pool list`:

```bash
[root@localhost ~]$ stratis pool list
Name              Total / Used / Free        Properties                                   UUID   Alerts
pool1   4 GiB / 867.01 MiB / 3.15 GiB   ~Le,~Ca,~Cr, Op   6b1e802b-a3ef-49b2-9bf5-d8c33049d902   WS001 
```

To add a new block device to an existing pool, run `stratis pool add-data`:

```bash
[root@localhost ~]$ stratis pool add-data pool1 /dev/sdd
[root@localhost ~]$ stratis pool list
Name            Total / Used / Free        Properties                                   UUID   Alerts
pool1   6 GiB / 1.01 GiB / 4.99 GiB   ~Le,~Ca,~Cr, Op   6b1e802b-a3ef-49b2-9bf5-d8c33049d902 
```

To display the block devices that are part of a pool, run `stratis blockdev list`:

```bash
[root@localhost ~]$ stratis blockdev list pool1
Pool Name   Device Node   Physical Size   Tier   UUID                                
pool1       /dev/sdb              2 GiB   DATA   1254c976-8f2b-4740-b0a7-e503679cea71
pool1       /dev/sdc              2 GiB   DATA   f5213395-d646-441e-b152-9dd6535720be
pool1       /dev/sdd              2 GiB   DATA   2dec2430-0f54-43b9-aede-ba18ed4ed67f
```

## Manage `stratis` filesystems

To create a filesystem from a pool, run `stratis filesystem create`:

```bash
[root@localhost ~]$ stratis filesystem create pool1 fs1
[root@localhost ~]$ stratis filesystem list
Pool    Filesystem   Total / Used / Free / Limit            Device                   UUID                                
pool1   fs1          1 TiB / 546 MiB / 1023.47 GiB / None   /dev/stratis/pool1/fs1   40f2b6df-eb43-455b-8385-62427d1fdc22
```

Like any other filesystem, to mount it persistently you need to add an entry to `/etc/fstab`. The entry will require the `x-systemd.requires=stratisd.service` option:

```bash
[root@localhost ~]$ lsblk -f /dev/stratis/pool1/fs1
NAME                                                                                FSTYPE FSVER LABEL UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
stratis-1-6b1e802ba3ef49b29bf5d8c33049d902-thin-fs-40f2b6dfeb43455b838562427d1fdc22 xfs                40f2b6df-eb43-455b-8385-62427d1fdc22
[root@localhost ~]$ grep '^UUID=40f2b6df-' /etc/fstab
UUID=40f2b6df-eb43-455b-8385-62427d1fdc22 /pool	xfs	defaults,x-systemd.requires=stratisd.service	0 0
[root@localhost ~]$ mount -av
/                        : ignored
/boot                    : already mounted
/boot/efi                : already mounted
none                     : ignored
mount: /pool does not contain SELinux labels.
       You just mounted a file system that supports labels which does not
       contain labels, onto an SELinux box. It is likely that confined
       applications will generate AVC messages and not be allowed access to
       this file system.  For more details see restorecon(8) and mount(8).
mount: (hint) your fstab has been modified, but systemd still uses
       the old version; use 'systemctl daemon-reload' to reload.
/pool                    : successfully mounted
```

Do NOT use `df` to query the filesystem space, it always displays `1TiB`. Use `stratis pool list` instead:

```bash
[root@localhost ~]$ df -h /dev/stratis/pool1/fs1 
Filesystem                                                                                       Size  Used Avail Use% Mounted on
/dev/mapper/stratis-1-6b1e802ba3ef49b29bf5d8c33049d902-thin-fs-40f2b6dfeb43455b838562427d1fdc22  1.0T   20G 1004G   2% /pool
[root@localhost ~]$ stratis pool list
Name            Total / Used / Free        Properties                                   UUID   Alerts
pool1   6 GiB / 1.54 GiB / 4.46 GiB   ~Le,~Ca,~Cr, Op   6b1e802b-a3ef-49b2-9bf5-d8c33049d902   WS001 
```
