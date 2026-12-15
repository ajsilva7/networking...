
![](../TRASH/ATTACH/IMAGES/Pasted%20image%2020261130122501.png)

- Physical router look like 

## internal parts 

![](../TRASH/ATTACH/IMAGES/Pasted%20image%2020261130124015.png)


# practical 

![](../TRASH/ATTACH/IMAGES/Pasted%20image%2020261130124735.png)

## **Step 1: Configure Router 1 (R1)**

```
enable
configure terminal

interface fa0/1
ip address 192.168.1.254 255.255.255.0
description default gateway
no shutdown
exit

interface fa0/0
ip address 200.200.200.1 255.255.255.252
description network
no shutdown
exit
```

**Command descriptions:**

- `enable` – Enters privileged EXEC mode.
    
- `configure terminal` – Enters global configuration mode to configure the router.
    
- `interface fa0/1` – Enters the configuration mode of FastEthernet0/1 (LAN-facing interface).
    
- `ip address` – Assigns an IP address and subnet mask.
    
- `description` – Adds a description to the interface.
    
- `no shutdown` – Administratively enables the interface.
    
- `exit` – Returns to the previous configuration mode.
### **DHCP Configuration on R1**

```
ip dhcp excluded-address 192.168.1.1 192.168.1.10

ip dhcp pool LAN1
network 192.168.1.0 255.255.255.0
default-router 192.168.1.254
dns-server 192.168.2.101
exit
```

|Command|Description|
|---|---|
|`ip dhcp excluded-address`|Prevents DHCP from assigning specific IP addresses to clients.|
|`ip dhcp pool LAN1`|Creates a DHCP pool named LAN1.|
|`network`|Defines the network from which DHCP assigns IP addresses.|
|`default-router`|Specifies the default gateway.|
|`dns-server`|Specifies the DNS server.|

### **Static Routing on R1**

```
ip route 192.168.2.0 255.255.255.0 200.200.200.2
```

|Parameter|Description|
|---|---|
|192.168.2.0|Destination network|
|255.255.255.0|Subnet mask of the destination network|
|200.200.200.2|Next-hop IP address|

```
end
wr
```

## **Step 2: Configure Router 2 (R2)**

```
enable
configure terminal

interface fa0/0
ip address 200.200.200.2 255.255.255.252
no shutdown
exit

interface fa0/1
ip address 192.168.2.254 255.255.255.0
no shutdown
exit
```

### **Static Routing on R2**

```
ip route 192.168.1.0 255.255.255.0 200.200.200.1
```

|Parameter|Description|
|---|---|
|192.168.1.0|Destination network|
|255.255.255.0|Subnet mask of the destination network|
|200.200.200.1|Next-hop IP address|

## **Step 3: Statically Assign IP Addresses to DNS, WEB1 and WEB2**

### **1. WEB1 Configuration**

|Parameter|Address|
|---|---|
|IP address|192.168.2.99|
|Subnet mask|255.255.255.0|
|Default gateway|192.168.2.254|
|DNS server|192.168.2.101|

Edit the HTTP text.

### **2. WEB2 Configuration**

|Parameter|Address|
|---|---|
|IP address|192.168.2.100|
|Subnet mask|255.255.255.0|
|Default gateway|192.168.2.254|
|DNS server|192.168.2.101|

Edit the HTTP text.

### **3. DNS Server Configuration**

|Parameter|Address|
|---|---|
|IP address|192.168.2.101|
|Subnet mask|255.255.255.0|
|Default gateway|192.168.2.254|
|DNS server|192.168.2.101|

Turn ON the DNS service.

Add the following DNS records:

|Domain name|IP address|Server|
|---|---|---|
|ajhr.in|192.168.2.99|WEB1|
|ajsec.in|192.168.2.100|WEB2|

## **Step 4: Enable DHCP and Test Connectivity**

1. Enable DHCP on all PCs.
    
2. Access the websites `ajhr.in` and `ajsec.in`.
    
3. Ping the R2 LAN interface.
```
ping 192.168.2.254
```

4. If everything is okay — **BOOM!**