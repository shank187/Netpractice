# NetPractice Project - 42 Network

## 🧠 Introduction

NetPractice is a networking simulation project at 42 that helps you understand the fundamentals of computer networking. It focuses on IP addressing, routing, subnetting, and communication between hosts and routers through a virtual lab. The project contains multiple levels, each introducing new networking concepts and requiring you to configure interfaces, routing tables, and subnet masks correctly.

I completed all three levels of NetPractice in under **10 minutes** after deeply understanding the logic behind subnets, routing, and IP relationships.

---

## 📘 What I Learned

### 1. **IP Addressing and Subnet Masks**

* Every device (host, router interface, or switch) must have a unique IP address within its subnet.
* Subnet masks define the size of the network and which IPs belong together.

  * Example: `192.168.1.0/24` → IPs from `192.168.1.1` to `192.168.1.254`
* I learned to recognize that if two devices share the same subnet, they can communicate directly without a router.

### 2. **Routing**

* When a host wants to reach another IP **outside its subnet**, it sends the packet to its **gateway** (router).
* Routers must know where to forward packets. If not, a **"no reverse way"** error occurs because the return path is missing.
* I learned to always add reverse routes to ensure bidirectional communication.

### 3. **Default Gateways**

* If no specific route matches, the router uses the **default route (0.0.0.0/0)** to forward traffic, often towards the Internet.
* I fixed many failed levels by adding a default route pointing to the next-hop router.

### 4. **Subnetting**

* Some levels required precise subnetting (like `/26`, `/27`, `/30`), and I learned that:

  * `/26` gives 62 usable IPs (for larger LANs)
  * `/27` gives 30 usable IPs (for smaller LANs)
  * `/30` gives 2 usable IPs (perfect for point-to-point links)
* If a link (like between R22 and H31) didn’t work with `/26`, it meant the **range didn’t include both IPs**. Changing to `/27` ensured both belonged to the same network.

### 5. **Switches**

* Switches operate on Layer 2 (Data Link). They don’t need IP addresses — they just forward frames within the same subnet.

### 6. **Troubleshooting**

Common errors I encountered and how I solved them:

| Error                    | Cause                                  | Fix                                             |
| ------------------------ | -------------------------------------- | ----------------------------------------------- |
| No reverse way           | Missing route back to source           | Add route or default route on the return router |
| Packet not for me        | Destination IP not in same subnet      | Adjust IP or subnet mask                        |
| Loop detected            | Incorrect routing or default route     | Review next-hop IP and remove circular routes   |
| No interface for gateway | Gateway not reachable or wrong network | Change gateway IP or subnet                     |

---

## ⚙️ How I Solved All 3 Levels

### **Level 1 - Basic IP Connection**

* Learned to assign matching IPs and subnet masks.
* Ensured each host’s gateway matched its connected router interface.

### **Level 2 - Multiple Networks**

* Introduced multiple routers.
* Configured routes to connect isolated networks.
* Used `/30` masks for router-to-router links.

### **Level 3 - Internet Connection & Reverse Way**

* Added default routes for Internet-facing routers.
* Ensured return routes were always defined to avoid "no reverse way" errors.
* Balanced subnets like `/26` and `/27` depending on host count and IP coverage.

I systematically traced each packet path using the simulator output and adjusted routes until all communication paths were complete and symmetrical.

---

## 🧩 Understanding Network Layers (Simplified)

### **1. Application Layer (Layer 7)**

* The topmost layer responsible for communication between software applications (e.g., HTTP, DNS, FTP).
* Example: When you type a URL, your browser sends a request at this layer.

### **2. Transport Layer (Layer 4)**

* Handles data transfer reliability and segmentation (e.g., TCP, UDP).
* TCP ensures ordered and error-checked delivery.

### **3. Network Layer (Layer 3)**

* Handles logical addressing (IP addresses) and routing between networks.
* Routers operate here.

### **4. Data Link Layer (Layer 2)**

* Handles physical addressing (MAC addresses) and switching within the same network.

### **5. Physical Layer (Layer 1)**

* The actual hardware medium: cables, signals, and bits.

---

## 🧱 IP Packet Structure (Simplified)

| Part                            | Description                                                 |
| ------------------------------- | ----------------------------------------------------------- |
| **Header**                      | Contains source & destination IPs, version, TTL, etc.       |
| **Payload**                     | The actual data (like part of a web page or message).       |
| **Trailer (in Ethernet frame)** | Contains CRC (error-checking bits). Ensures data integrity. |

The **IP layer itself has no trailer**, but the **Data Link layer (Ethernet)** adds one to detect transmission errors.

---

## 📤 Submission Guide

For the 42 submission:

1. Push your `.json` configuration file (your saved NetPractice solutions).
2. Include **only one README.md** file explaining your understanding, challenges, and solutions.
3. Commit and push to your repository:

   ```bash
   ```

git add README.md your_config.json
git commit -m "NetPractice project complete"
git push

```

---

## ✅ Evaluation Preparation Tips

During the evaluation:
- Be ready to explain **why each subnet mask** was chosen.
- Explain **why reverse routes are required** for bidirectional communication.
- Know how **default routes** work.
- Be comfortable explaining the **7 OSI layers**, especially **Network** and **Data Link** layers.
- Be able to fix a broken configuration quickly by identifying which route or IP is missing.

---

## 💡 Final Advice
NetPractice is all about logic — not memorization. Understand **how data flows**, how routers **decide paths**, and how subnets **group devices**. Once you understand these, every level becomes a puzzle you can solve in under 5 minutes.

> "Networking is like sending a letter — if the sender, receiver, and post offices all know each other’s routes, the delivery is instant."

---

**Author:** Aymane El Bour  | **Login:** Aelbour
**Project:** NetPractice - 42 Network  
**Completed:** All 3 levels in under 6 minutes
```
