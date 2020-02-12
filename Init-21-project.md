## [Subject](https://github.com/eldarknz/21school_projects/blob/master/subjects/init.en.pdf)
***
## Network
### 01. Get the list of the network interfaces of the machine without displaying any detail for these interfaces. Only the list of names.
Answer
```bash
ifconfig -l | tr " " "\n"
```
_Explanation_

> The `ifconfig` utility is used to assign an address to a network interface and/or configure network interface parameters.

> The `-l` flag may be used to list all available interfaces on the system, with no other additional information.  Use of this flag is mutually exclusive with all other flags and commands, except for `-d` (only list interfaces that are down) and `-u` (only list interfaces that are up).

> The `tr` utility copies the standard input to the standard output with substitution or deletion of selected characters.
### 02. Identify and display the Ethernet interface characteristics:
### - 02(a). Identify broadcast address
Answer
```bash
ls
```
### - 02(b). Identify all IP adresses which are part of the same subnet
Answer
```bash
ls
```
### 03. Identify the MAC address of the Wi-Fi card
Answer
```bash
ls
```
### 04. Identifiy the default gateway in the routing table
Answer
```bash
ls
```
### 05. Identify the IP address of the DNS that responds to the following url: slash16.org
Answer
```bash
ls
```
### 06. Get the complete path of the file that contains the IP address of the DNS server you’re using
Answer
### 07. Query an external DNS server on the slash16.org domain name (ie. : google 8.8.8.8)
Answer
### 08. Find the provider of slash16.org
Answer
### 09. Find the external IP of 42.fr
Answer
### 10. Identify the network devices between your computer and the slash16.org domain
Answer
### 11. Use the output of the previous command to find the name and IP address of the device that makes the link between you (local network) and the outside world
Answer
### 12. Find the IP that was assigned to you by dhcp server
Answer
### 13. Thanks to the previous question and the reverse DNS find the name of your host
Answer
### 14. What file contains the local DNS entries?
Answer
### 15. Make the intra.42.fr address reroute to 46.19.122.85
Answer
***
## System
***
## Scripts
***
