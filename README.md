*This project was created as part of the 42 curriculum by muayna.*

## Description

The goal of the NetPractice project is to teach:

- subnetting logic,
- IP and broadcast concepts,
- the basic structure and functions of devices used when building network systems.

It also helps learners understand:

- basic network architecture,
- network devices,
- and fundamental networking terms.

## Instructions

The `.json` files in this Git repository are configuration files for solved exercises.  
If you place them in the correct location inside NetPractice, you can view the completed configurations.

To run and examine the project:

1. Go to the project page on **intra**.
2. Download `net_practice.1.9.tgz`.
3. Run it.

When you run it, it starts a website in the background where you can access and view all exercises.

## Resources

- Cisco training materials published for **CCNA** (they cover this project's topics and more advanced content)
- [Introduction to Subnetting – GeeksforGeeks](https://www.geeksforgeeks.org/computer-networks/introduction-to-subnetting/)
- [Network Devices: Hub, Repeater, Bridge, Switch, Router, Gateways – GeeksforGeeks](https://www.geeksforgeeks.org/computer-networks/network-devices-hub-repeater-bridge-switch-router-gateways/)
- [What is a Network Switch and How Does it Work? – GeeksforGeeks](https://www.geeksforgeeks.org/computer-networks/what-is-a-network-switch-and-how-does-it-work/)
- [Open Systems Interconnection (OSI) Model – GeeksforGeeks](http://geeksforgeeks.org/computer-networks/open-systems-interconnection-model-osi/)
- [Layer 2, Layer 3, and Layer 4 Switches – Black Box](https://www.blackbox.com/insights/blackbox-explains/inner/detail/networking/connectivity/layer-2-layer-3-and-layer-4-switches)

### AI Usage

I used only one AI tool in this project: **Claude** (Anthropic). I used it for three tasks:

- **README formatting:** I used Claude to structure and format the README, including this Resources section and the AI usage statement.
- **Summarizing long materials:** Instead of reading some of the long articles and the Cisco CCNA training documents in full, I asked Claude to summarize them to save time, then used those summaries to understand the main points (network devices, the OSI model, subnetting, and Layer 2/3/4 switches).
- **Getting unstuck:** I asked Claude for help when I got stuck on exercises.

Claude was not used for any other part of the project.

### 🌐 Networking Notes

This repository contains my solved configurations and study notes for NetPractice.

#### 🔥 Firewall

Firewalls can sometimes be just software, and sometimes software + a dedicated device.

Based on my experience in the field, I'd rank Fortinet as number one in this area. Firewalls like this — software or hardware — filter traffic going from the local network to the internet, and from the internet to the local network.

The filters and rules are set by IT staff. For example, I once set up a filter system that automatically rejected every connection coming from the following countries:

​```
Afghanistan
Kuwait
Russia
India
​```

Traffic from those IP addresses could only be established with my explicit approval.

Automatic filters like this keep uninformed users safe, and they also protect company data.

#### 🧱 Basic Network Devices

A simple network must consist of the following devices:

​```
AP (Access Point)
Router
Modem
​```

Nowadays a single device can handle all three roles, but that wasn't always the case.

Coming to today, these devices I mentioned are usually enough for a home network — in fact, a modem alone is often enough now, since it can handle all three roles by itself.

In companies, the situation is different: the three basic devices are still required, and on top of that, switches and firewall devices come into play.

#### 📡 Router

A router is a network device that connects different networks together and forwards data packets between them. Its most common job is connecting your local network (LAN) to the internet (WAN).

##### What it does

- **Routing:** It looks at the destination IP address of each packet and decides which way (which interface or next hop) to send it, using a **routing table**.
- **Default gateway:** For the devices in a local network, the router is usually the default gateway. Any traffic that is not for the local network is sent to the router.
- **Separating networks:** Each router interface belongs to a different network (subnet). Because of this, a router also limits broadcast traffic: broadcasts do not pass through a router.
- **NAT (Network Address Translation):** It translates private IP addresses used inside the local network into the single public IP address used on the internet, and translates the replies back.
- **DHCP:** Many routers also hand out IP addresses automatically to devices on the network.
- **Basic security:** Routers can filter traffic with simple rules (ACLs) and often include a basic firewall.

##### Router vs. Switch

| | Switch | Router |
|---|---|---|
| Works with | MAC addresses (Layer 2) | IP addresses (Layer 3) |
| Connects | Devices inside the same network | Different networks together |
| Broadcasts | Forwards them inside the network | Blocks them between networks |

> Layer 3 switches can do some routing, but a real router is still needed to connect to other networks such as the internet.

##### Routing table

A routing table is a list of rules. Each rule says "to reach this network, send the packet to this next hop through this interface". It is filled in two ways:

- **Static routing:** An administrator writes the routes manually. Simple, but it does not adapt to changes.
- **Dynamic routing:** Routers share information with each other using protocols such as RIP, OSPF or BGP, and update their tables automatically.

If no specific route matches, the packet follows the **default route** (`0.0.0.0/0`), usually towards the internet.

#### 🔀 Switch

First of all, there are smart (managed) and dumb (unmanaged) switches. As the name suggests, managed switches run internal software that provides a management interface. Through this management interface you can control things like opening/closing specific ports, which IP is sending/receiving data to/from which port, the switch's current load, and so on. Their price is considerably higher than unmanaged switches. An unmanaged switch, as the name implies, is a plug-and-play device whose only purpose is to exchange data between its ports.

In short, a managed switch can do everything an unmanaged switch does, but an unmanaged switch cannot do what a managed switch does.

Switches are also divided into layers. Briefly:

##### 🟦 Layer 2
These switches work in a very simple way — they route traffic between ports at the hardware level, using the MAC addresses of the connected devices. In software, they maintain a MAC address table and route based on that. These are usually the unmanaged, plug-and-play switches, because since routing is done via MAC address, they don't support most internet routing policies.

##### 🟩 Layer 3
These switches are similar to Layer 2, but differ in one key way: they maintain both a MAC table and an IP table for devices, meaning they can route traffic based on both IP and MAC address. This is useful because, being part of the broader network, they support most internet routing policies and can route between IPs — not quite like a router, but you get the idea. Aside from that, these devices can also be either managed or unmanaged, though they are usually managed.

##### 🟨 Layer 4
These switches are referred to in the industry as "layer 4–7" switches or "multi-layer" switches. Switches at this layer are known for their QoS feature — QoS, in short, optimizes network traffic by prioritizing it. Devices at this layer also provide more management tools and data, log connected devices from start to finish, and have better routing mechanisms. They analyze more effectively what needs to be routed where.

##### 🟥 Layer 7
These can forward incoming HTTP requests directly to the server or wherever they need to go, with a routing mechanism smarter than all the other layers. They offer features like deep packet inspection. However, they are very expensive.

> Overall, in my estimation, for everyday use or mid-sized companies, Layer 4 at most is what you'll need. You won't have much need for Layer 7.

#### 🔢 TCP/IP Addressing

An IP address is basically like the ID number of a device on the network it's connected to. It's independent of the MAC address. An IP address looks something like this — for example:

​```
192.168.1.0
10.0.0.10
​```

#### IP Addressing Notes

IP addresses are divided into two types: **public** and **private** IP addresses. In short, the public address is the IP address through which you send data to the internet — that is, the IP address of your modem's leg facing the outside network. The private IP is the IP address that your modem assigns to devices on the local network.

##### Subnet Masks

A subnet mask allows you to segment IP addresses and open up more room in the local network for additional devices. For example, it can look like `255.255.255.0` or `255.0.0.0`. The distinction here is this: wherever there is a `255`, that subnet has locked up 255 IP addresses, but the parts that are `0` can obtain IP addresses for 255 devices.

For example, let's say we have a local network running on `192.168.1.0` with a subnet of `255.255.255.0`. Now, this network's IP range is between `192.168.1.1` and `192.168.1.255`.

If you set the subnet to `255.255.0.0`, it can obtain IP addresses between `192.168.0.1` and `192.168.255.255`. Logically, the total number of devices that can obtain an IP is 65,536, and the calculation is as follows:

​```
255.255.0.0
11111111.11111111.00000000.00000000
​```

Each `255` is actually one byte. It consists of 8 bits, and every bit that is `1` is closed — closed off for devices to use as an IP. That's why we look at the bits that are `0`, and in total that gives 2 to the power of 16, which equals 65,536.

##### Default Gateways

The default gateway is the IP address of the device through which a device will send its data traffic to the outside internet. Usually, the default gateway is the router. This device also sends the IP address to the device.

Routers distribute these IP addresses. Each device requests an IP number for itself, and the router assigns one IP address to each device. IP addresses are split into two parts: the network ID and the host ID (I'll explain this in detail in the subnet section).

#### 🧅 OSI Model

The OSI (Open Systems Interconnection) model splits network communication into 7 layers. Each layer has its own job and only talks to the layer directly above and below it. Data goes down the layers on the sender (encapsulation) and up the layers on the receiver (decapsulation).

| # | Layer | Mnemonic | Data unit | Main job | Examples |
|---|---|---|---|---|---|
| 7 | Application | **A**ll | Data | Network services for user applications | HTTP, DNS, SMTP |
| 6 | Presentation | **P**eople | Data | Data format, encryption, compression | TLS/SSL, JPEG |
| 5 | Session | **S**eem | Data | Opens, manages and closes sessions | NetBIOS, RPC |
| 4 | Transport | **T**o | Segment | End-to-end delivery, ports, reliability | TCP, UDP |
| 3 | Network | **N**eed | Packet | IP addressing and routing between networks | IP, Router |
| 2 | Data Link | **D**ata | Frame | Delivery inside a network using MAC addresses | Ethernet, Switch |
| 1 | Physical | **P**rocessing | Bits | Sends raw bits over cables or signals | Cables, Hub |

> Memory trick (7 to 1): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

Layer 3 is the most important one for NetPractice (IP addresses, subnets, gateways). It also explains the Layer 2/3/4 switch terms above: a Layer 2 switch uses MAC addresses, a Layer 3 switch also uses IPs, and a Layer 4 switch can also use ports.