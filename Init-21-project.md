## [Subject](https://github.com/eldarknz/21school_projects/blob/master/subjects/init.en.pdf)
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
### - (a). Identify broadcast address
Answer
```bash
ifconfig | grep broadcast | awk '{print $6}'
```
> `ifconfig` see the answer to question №01.

> `grep` - file pattern searcher. The `grep` utility searches any given input files, selecting lines that match one or more patterns.

> `awk` - pattern-directed scanning and processing language. `awk`  scans  each  input  file for lines that match any of a set of patterns. In `awk`, curly braces `{}` are used to group blocks of code together, similar to C. Inside our block of code, we have a single print command. In `awk`, when a `print` command appears by itself, the full contents of the current line are printed. When you pass the string number (eg. `$1`) to the print command, it prints line at the passed number.

### - (b). Identify all IP adresses which are part of the same subnet
Answer
```bash
arp -a | awk '{print $2}' | tr -d "(" | tr -d ")"
```
_Explanation_

> `arp` (Address Resolution Protocol) is a communication protocol used for discovering the link layer address, such as a MAC address, associated with a given internet layer address, typically an IPv4 address.

> With `-a` flag the program displays or deletes (with `-d` flag) all of the current ARP entries.

> Example `arp -a` output: <br> `(192.168.20.40) at 78:7b:8a:d6:b7:e7 on en0 ifscope [ethernet]`

>  192.168.20.40 - network adress <br> 78:7b:8a:d6:b7:e7 - MAC adress <br> en0 - interface id <br> ifscope - identifies that the ip address (at the beginning of the line), is routed to the en0 adapter. <br> [ethernet] - hardware

> `awk` see the answer to question №02.

> `tr` see the answer to question №01. The `-d` flag delete characters in string1 from the input.

### 03. Identify the MAC address of the Wi-Fi card
Answer
```bash
networksetup -getmacaddress 'Wi-Fi' | awk '{print $3}'
```
_Explanation_

> The `networksetup` command is used to configure network settings typically configured in the System Preferences application.

> The `-getmacaddress` flag displays ethernet (or Wi-Fi) address for hardwareport or device specified.

> `awk` see the answer to question №02.

### 04. Identifiy the default gateway in the routing table
Answer
```bash
netstat -nr | grep default | head -1 | awk '{print $2}'
```
_Explanation_

> The `netstat` command symbolically displays the contents of network-related data structures.

> The `-n` flag show network addresses as numbers (normally netstat interprets addresses and attempts to display them symbolically).  This option may be used with any of the display formats.

> The `-r` flag show the routing tables.

> `grep` see the answer to question №02.

> `head` command display first lines of a file. This filter displays the first count lines or bytes of each of the specified files, or of the standard input if no files are specified.  If count is omitted it defaults to 10.

> `awk` see the answer to question №02.

### 05. Identify the IP address of the DNS that responds to the following url: slash16.org
Answer
```bash
nslookup slash16.org | grep Server: | awk '{print $2}'
```
_Explanation_

> `nslookup` is a network administration command-line tool available in many computer operating systems for querying the Domain Name System (DNS) to obtain domain name or IP address mapping, or other DNS records. The name "nslookup" means "name server lookup".

> `grep` see the answer to question №02.

> `awk` see the answer to question №02.

### 06. Get the complete path of the file that contains the IP address of the DNS server you’re using
Answer
```bash
/etc/resolv.conf
```
_Explanation_

> `resolv.conf` — configuration file contains information that allows the computer to convert alphanumeric domain names to digital IP addresses.

### 07. Query an external DNS server on the slash16.org domain name (ie. : google 8.8.8.8)
Answer
```bash
nslookup slash16.org 8.8.8.8
```
_Explanation_

> `nslookup` see the answer to question №05.

> `8.8.8.8` is the DNS address of Google. More information in `man nslookup`.

### 08. Find the provider of slash16.org
Answer

> At first we need to find out IP address of slash16.org.
```bash
nslookup slash16.org | grep Address | sed -n 2p | awk '{print $2}'
```
> The we can use `whois [ip address]` in Terminal to find out the provider by IP address.

### 09. Find the external IP of 42.fr
Answer
```bash
nslookup 42.fr | grep Address | awk '{if(NR>1)print $2}'
```
### 10. Identify the network devices between your computer and the slash16.org domain
Answer
```bash
traceroute slash.org
```
### 11. Use the output of the previous command to find the name and IP address of the device that makes the link between you (local network) and the outside world
Answer
```bash

```
### 12. Find the IP that was assigned to you by dhcp server
Answer
```bash

```
### 13. Thanks to the previous question and the reverse DNS find the name of your host
Answer
```bash

```
### 14. What file contains the local DNS entries?
Answer
```bash

```
### 15. Make the intra.42.fr address reroute to 46.19.122.85
Answer
```bash

```
## System
## Scripts
