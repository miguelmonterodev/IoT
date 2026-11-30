# Lab - Map the Internet
(Microsoft Windows Systems)
```powershell
tracert <destination network name or end device address>
```
(UNIX, Linux systems, and Cisco devices, such as switches and routers)
```bash
traceroute <destination network name or end device address>
```
Both tracert and traceroute determine the route taken by packets across an IP network.

The tracert (or traceroute) tool is often used for network troubleshooting. By showing a list of routers that have been traversed by a packet, the user can identify the path taken to reach a particular destination on the network or across internetworks. Each router represents a point where one network connects to another network and through which the data packet was forwarded. The number of routers is known as the number of hops the packet traveled from source to destination.

Command line-based route tracing tools are usually embedded with the operating system of the end device. This activity should be performed on a computer that has internet access and access to a command line.

Network connectivity to a destination host (Test whether a host is reachable)
|Location | Regional Internet Registry (RIR) website |
| :---: | :---: |
| Africa | www.afrinic.net |
| Australia | www.apnic.net |
| Europe | www.ripe.net |
| South America | www.lacnic.net |
| North America | www.arin.net |

Determine Connectivity
```bash
ping www.afrinic.net
```
Trace Route to a remote server 
```Bash
traceroute www.afrinic.net
```
Each hop in the **traceroute** results displays the routes that the packets take when traveling to the final destination. The PC sends three ICMP echo request packets to the remote host. Each router in the path decrements the time to live (TTL) value by 1 before passing it onto the next system. When the decremented TTL value reaches 0, the router sends an ICMP Time Exceeded message back to the source with its IP address and the current time. When the final destination is reached, an ICMP echo reply is sent to the source host.

The web-based tool at http://whois.domaintools.com/ can be used to determine the owners of both the resulting IP address and domain names shown in the tracert tools output.

Network outages, high traffic loads, firewall blocking ICMP packets, ACL on intermediary devices prevents ICMP packets and asymmetric forwarding paths can affect trace route results.







