
> 1. Create Python's virtualenv 

```bash
napalm_ws$ virtualenv venv
napalm_ws$ source venv/bin/activate
napalm_ws$ pip install napalm
```
-------------
> 2. Create [NX-OS Sandbox](https://developer.cisco.com/site/nx-os/)
-------------
> 3. [Install OpenConnect VPN to connect NX-OS Sandbox](https://developer.cisco.com/docs/sandbox/#!tips-tricks/linux-openconnect-vpn-client)
```bash
$ sudo apt-get install openconnect -y
$ sudo openconnect devnetsandbox-us-sjc.cisco.com:20153
Username:hubblockch
Password:
```
This will connect to the Cisco's devnet VPN

--------------------

> 4. In new terminal connect to the device using ssh
```bash
$ ssh admin@10.10.20.58
```

----------------------

> 5. Run Python script get fetch NX-OS details using API
```bash
napalm_pkg$ python nx_os.py

```
```
get facts:  {"uptime": 8389, "vendor": "Cisco", "hostname": "sbx-n9kv", "fqdn": "sbx-n9kv", "os_version": "9.2(1)", "serial_number": "93T4P2MEWPO", "model": "Nexus9000 9000v Chassis", "interface_list": ["mgmt0", "Ethernet1/1", "Ethernet1/2", "Ethernet1/3", "Ethernet1/4", "Ethernet1/5", "Ethernet1/6", "Ethernet1/7", "Ethernet1/8", "Ethernet1/9", "Ethernet1/10", "Ethernet1/11", "Ethernet1/12", "Ethernet1/13", "Ethernet1/14", "Ethernet1/15", "Ethernet1/16", "Ethernet1/17", "Ethernet1/18", "Ethernet1/19", "Ethernet1/20", "Ethernet1/21", "Ethernet1/22", "Ethernet1/23", "Ethernet1/24", "Ethernet1/25", "Ethernet1/26", "Ethernet1/27", "Ethernet1/28", "Ethernet1/29", "Ethernet1/30", "Ethernet1/31", "Ethernet1/32", "Ethernet1/33", "Ethernet1/34", "Ethernet1/35", "Ethernet1/36", "Ethernet1/37", "Ethernet1/38", "Ethernet1/39", "Ethernet1/40", "Ethernet1/41", "Ethernet1/42", "Ethernet1/43", "Ethernet1/44", "Ethernet1/45", "Ethernet1/46", "Ethernet1/47", "Ethernet1/48", "Ethernet1/49", "Ethernet1/50", "Ethernet1/51", "Ethernet1/52", "Ethernet1/53", "Ethernet1/54", "Ethernet1/55", "Ethernet1/56", "Ethernet1/57", "Ethernet1/58", "Ethernet1/59", "Ethernet1/60", "Ethernet1/61", "Ethernet1/62", "Ethernet1/63", "Ethernet1/64", "Ethernet1/65", "Ethernet1/66", "Ethernet1/67", "Ethernet1/68", "Ethernet1/69", "Ethernet1/70", "Ethernet1/71", "Ethernet1/72", "Ethernet1/73", "Ethernet1/74", "Ethernet1/75", "Ethernet1/76", "Ethernet1/77", "Ethernet1/78", "Ethernet1/79", "Ethernet1/80", "Ethernet1/81", "Ethernet1/82", "Ethernet1/83", "Ethernet1/84", "Ethernet1/85", "Ethernet1/86", "Ethernet1/87", "Ethernet1/88", "Ethernet1/89", "Ethernet1/90", "Ethernet1/91", "Ethernet1/92", "Ethernet1/93", "Ethernet1/94", "Ethernet1/95", "Ethernet1/96", "Ethernet1/97", "Ethernet1/98", "Ethernet1/99", "Ethernet1/100", "Ethernet1/101", "Ethernet1/102", "Ethernet1/103", "Ethernet1/104", "Ethernet1/105", "Ethernet1/106", "Ethernet1/107", "Ethernet1/108", "Ethernet1/109", "Ethernet1/110", "Ethernet1/111", "Ethernet1/112", "Ethernet1/113", "Ethernet1/114", "Ethernet1/115", "Ethernet1/116", "Ethernet1/117", "Ethernet1/118", "Ethernet1/119", "Ethernet1/120", "Ethernet1/121", "Ethernet1/122", "Ethernet1/123", "Ethernet1/124", "Ethernet1/125", "Ethernet1/126", "Ethernet1/127", "Ethernet1/128", "port-channel11", "loopback1", "Vlan1", "Vlan100", "Vlan101", "Vlan102", "Vlan103", "Vlan104", "Vlan105"]}
```
-----------------
[NX-API reference](https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus9000/sw/6-x/programmability/guide/b_Cisco_Nexus_9000_Series_NX-OS_Programmability_Guide/b_Cisco_Nexus_9000_Series_NX-OS_Programmability_Configuration_Guide_chapter_0101.pdf)