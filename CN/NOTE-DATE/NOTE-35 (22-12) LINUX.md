
![](../TRASH/ATTACH/IMAGES/Pasted%20image%2020261222141742.png)



![](../TRASH/ATTACH/IMAGES/Pasted%20image%2020261222141954.png)
## **1. What is Linux?**

Technically, Linux is an open-source kernel that manages computer hardware and system resources.

In everyday usage, Linux also refers to operating systems built around the Linux kernel, such as Kali Linux, Ubuntu and Debian.

### **Why do we use Linux?**

- Open-source and customizable.
    
- Powerful command-line interface.
    
- Widely used in servers and cloud computing.
    
- Supports networking and cybersecurity tools.
    
- Provides strong security and permission mechanisms.
    
- Supports automation through scripting.

## **2. Linux architecture**

Simplified architecture showing a command-line interaction. GUI applications can also communicate with the kernel without using a shell.

### **A. Hardware**

Hardware refers to the physical components of a computer.

Examples: CPU, RAM, SSD, keyboard and network interface card (NIC).

### **B. Kernel**

The kernel is the core component of an operating system. It manages hardware and provides essential services to software.

Its responsibilities include:

|Function|Responsibility|
|---|---|
|Process management|Manages running programs|
|Memory management|Allocates and manages RAM|
|Device management|Communicates with hardware|
|Filesystem management|Manages access to files|
|Network management|Handles network communication|
|Security|Enforces access permissions|

### **C. Shell**

A shell is a command interpreter that allows users to interact with the operating system.

Examples:

- Bash — Bourne Again Shell
    
- Zsh — Z Shell
    
- Fish — Friendly Interactive Shell
    
- Sh — Bourne-style shell

Kali Linux commonly uses Zsh as its default interactive shell.

### **D. Terminal**

A terminal provides an interface through which you can interact with a shell.

**Remember:** The terminal is the interface, while the shell interprets commands.

## **3. How does a Linux command work?**

Suppose you enter the following command:

```
mkdir AJ
```

This command creates a directory named `AJ`.

![](../TRASH/ATTACH/IMAGES/Pasted%20image%2020261228173500.png)

## **4. Practical lab**

Open your Kali Linux terminal. I am assuming you already have Kali Linux installed.

Execute these commands individually and observe their outputs.

|Command|Purpose|
|---|---|
|`uname`|Display kernel name|
|`uname -r`|Display kernel release|
|`uname -a`|Display detailed system information|
|`whoami`|Display current username|
|`echo $SHELL`|Display configured login shell|
|`ps -p $$`|Identify the current shell process|
|`cat /etc/os-release`|Display Linux distribution information|
|`lscpu`|Display CPU information|
|`free -h`|Display memory information|
|`lsblk`|Display block storage devices|

### **Example output**

Kali Linux — Terminal

┌──(aj㉿kali)-[~]  
└─$ uname

Linux

┌──(aj㉿kali)-[~]  
└─$ echo $SHELL

/usr/bin/zsh

┌──(aj㉿kali)-[~]  
└─$ whoami

aj

Your actual output may differ depending on your system configuration.

![](../TRASH/ATTACH/IMAGES/Pasted%20image%2020261222143115.png)


![](../TRASH/ATTACH/IMAGES/Pasted%20image%2020261222143538.png)

![](../TRASH/ATTACH/IMAGES/Pasted%20image%2020261222145730.png)

![](../TRASH/ATTACH/IMAGES/Pasted%20image%2020261222143552.png)

- Indian Linux


![](../TRASH/ATTACH/IMAGES/Pasted%20image%2020261222145821.png)

![](../TRASH/ATTACH/IMAGES/Pasted%20image%2020261222150508.png)

![](../TRASH/ATTACH/IMAGES/Pasted%20image%2020261222150523.png)

![](../TRASH/ATTACH/IMAGES/Pasted%20image%2020261222150555.png)

![](../TRASH/ATTACH/IMAGES/Pasted%20image%2020261222150803.png)