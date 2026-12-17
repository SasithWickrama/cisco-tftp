# Import a Router Config File from a TFTP Server (Restore a Cisco Router Config)

A Cisco Packet Tracer lab: a replacement router (2811) gets the configuration that was backed up from the original router (2911).

Reference video: [How to Import Router Config File from TFTP Server](https://www.youtube.com/watch?v=CRzMng8YvzA&t=7s)

## Topology

Router1 (2911) is disconnected and Router2 (2811) takes its place.

![Restore topology](images/topology-restore.png)

| Device  | Interface | IP address    | Subnet mask   |
|---------|-----------|---------------|---------------|
| Router2 | Fa0/0     | 192.168.10.1  | 255.255.255.0 |
| Laptop1 | Fa0       | 192.168.10.10 | 255.255.255.0 |
| Server0 | Fa0       | 192.168.10.11 | 255.255.255.0 |

## Prerequisites

The backup file `router_r1_backup.cfg` is on the TFTP server and the TFTP service is **On**.

![Laptop IP configuration](images/laptop-ip.png)

![Server IP configuration](images/server-ip.png)

![TFTP service with the backup file](images/tftp-service.png)

## Step 1: Give the new router an IP address

The router needs an address before it can reach the TFTP server.

```
enable
configure terminal
interface fastEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
exit
```

## Step 2: Check connectivity

```
show ip interface brief
ping 192.168.10.11
```

`FastEthernet0/0` should show `up / up`, and the ping to the server should succeed.

## Step 3: Import the configuration

```
copy tftp: running-config
```

| Prompt                                  | Enter                  |
|-----------------------------------------|------------------------|
| Address or name of remote host []?      | `192.168.10.11`        |
| Source filename []?                     | `router_r1_backup.cfg` |
| Destination filename [running-config]?  | press **Enter**        |

Result:

```
Loading router_r1_backup.cfg from 192.168.10.11: !
[OK - 828 bytes]
```

The prompt changes from `Router#` to `R1#`, showing that the hostname was applied.

## Step 4: Verify

```
show running-config
show ip interface brief
```

Check that the hostname, `enable secret`, `user1` and `line vty` `login local` settings are present.

## Step 5: Save the configuration

```
copy running-config startup-config
```

Press **Enter** to accept the default filename. The running configuration is lost on reload if you skip this.

## Notes

- **Different router models:** the backup uses `GigabitEthernet0/x` (2911), but the 2811 has `FastEthernet0/x`. The interface settings from the file do not carry over, so configure the interfaces by hand (Step 1).
- **Merge, not replace:** copying into `running-config` adds the file to the current configuration.
- The passwords in this lab are for practice only.
