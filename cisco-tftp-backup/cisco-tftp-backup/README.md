# Cisco Router Configuration Backup with TFTP

A Cisco Packet Tracer lab: configure a router, then back up its running configuration to a TFTP server.

## Topology

![Network topology](images/topology.png)

| Device  | Model    | Interface | IP address    | Subnet mask   | Default gateway |
|---------|----------|-----------|---------------|---------------|-----------------|
| R1      | 2911     | Gi0/0     | 192.168.10.1  | 255.255.255.0 | -               |
| Switch0 | 2950-24  | -         | -             | -             | -               |
| Laptop1 | Laptop   | Fa0       | 192.168.10.10 | 255.255.255.0 | 192.168.10.1    |
| Server0 | Server   | Fa0       | 192.168.10.11 | 255.255.255.0 | 192.168.10.1    |

## Step 1: Set the laptop IP address

**Laptop1 > Desktop > IP Configuration**

![Laptop IP configuration](images/laptop-ip.png)

## Step 2: Set the server IP address

**Server0 > Desktop > IP Configuration**

![Server IP configuration](images/server-ip.png)

## Step 3: Enable the TFTP service

**Server0 > Services > TFTP > On**

The screenshot was taken after the backup, so `router_r1_backup.cfg` is already listed.

![TFTP service](images/tftp-service.png)

## Step 4: Configure the router

Answer `no` to the initial configuration dialog, then enter:

```
enable
configure terminal
hostname R1
interface gigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
enable secret ccna
username user1 privilege 15 secret cisco
line vty 0 4
 login local
 transport input all
 exit
exit
```

> The passwords are for this lab only. Do not use them on real equipment.

## Step 5: Verify

```
show ip interface brief
show running-config
ping 192.168.10.11
```

`GigabitEthernet0/0` should show `up / up`.

## Step 6: Save the configuration

```
copy running-config startup-config
```

Press **Enter** at `Destination filename [startup-config]?`. Typing `yes` or another word causes an error.

## Step 7: Back up to the TFTP server

```
copy running-config tftp:
```

| Prompt                             | Enter                  |
|------------------------------------|------------------------|
| Address or name of remote host []? | `192.168.10.11`        |
| Destination filename [R1-confg]?   | `router_r1_backup.cfg` |

Expected result:

```
Writing running-config....!!
[OK - 828 bytes]
828 bytes copied in 3.009 secs (275 bytes/sec)
```

Confirm that the file appears in **Server0 > Services > TFTP**.

## Restoring the backup (optional)

```
copy tftp: running-config
```

Enter `192.168.10.11` as the host, `router_r1_backup.cfg` as the source file, and accept the default destination. This merges the file into the current configuration rather than replacing it.

## Notes

- TFTP uses UDP port 69 and has no authentication or encryption, so use it only on trusted networks.
