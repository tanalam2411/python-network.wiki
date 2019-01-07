
## Napalm Cisco NX-OS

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
```
