# Static NAT and PAT (Packet Tracer)

## Objective

I tested NAT in both directions. First, I used PAT to let devices in different VLANs share one public IP address. Then I configured static NAT so the Internet Server could reach SRV1 using a dedicated public address.

## Topology

![Campus network and simulated Internet](images/01-network-topology.png)

| VLAN | Subnet |
| --- | --- |
| 10 | 192.168.10.0/26 |
| 20 | 192.168.20.0/27 |
| 30 | 192.168.30.0/28 |
| 40 | 192.168.40.0/29 |

## Outbound Traffic with PAT

Before configuring NAT, I tried to ping the Internet Server from the campus network. The ping failed.

![Failed ping before NAT](images/02-failed-ping-before-nat.png)

On R3, I configured G0/0 and G0/1 as `ip nat inside` and G0/2 as `ip nat outside`.

![Inside and outside interface configuration](images/03-nat-inside-outside.png)

I checked `show ip nat statistics` before enabling PAT. R3 showed both inside interfaces and the outside interface, with no dynamic mappings yet.

![NAT statistics before enabling PAT](images/04-pat-configuration.png)

I used ACL 1 to match VLANs 10, 20 and 30. With `overload`, devices in these VLANs share the IP address on G0/2 (`203.0.113.2`).

```cisco
ip nat inside source list 1 interface GigabitEthernet0/2 overload
```

### Verification

I repeated the ping after configuring PAT and received replies.

![Successful outbound ping after enabling PAT](images/05-pat-ping-success.png)

I ran `show ip nat translations` to compare the private addresses in the **Inside local** column with the shared address in **Inside global**. For ping traffic, PAT uses ICMP identifiers to keep track of which device should receive each reply.

![PAT entries in the NAT translation table](images/06-nat-translations.png)

## Inbound Traffic with Static NAT

For the second test, I wanted the Internet Server to initiate the ping. I mapped SRV1's private address to a dedicated public address in the lab.

| Device | Inside local | Inside global |
| --- | --- | --- |
| SRV1 | 192.168.40.2 | 203.0.113.10 |

```cisco
ip nat inside source static 192.168.40.2 203.0.113.10
```

On the ISP router, I added a host route for `203.0.113.10/32` via R3 (`203.0.113.2`). Then I checked the static entry on R3.

![Static NAT entry for SRV1](images/07-static-nat-translation.png)

### Verification

From the Internet Server, I pinged SRV1's public address.

```text
ping 203.0.113.10
```

I received all four replies with 0% packet loss.

![Ping from the Internet Server to SRV1's public address](images/08-static-nat-external-ping-success.png)

## Configuration Files

- [R3-EDGE](config/R3-Edge.txt)
- [ISP](config/ISP.txt)
