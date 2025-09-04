# 🛠️ Systemadministration Project  

This project was developed as part of the **Systemadministration course**.  
The main goal was to **design, configure, and automate a complete Linux-based client/server environment**.  

We started by **configuring all services manually** (on router, server, and clients) and later **automated the entire setup with Ansible**.  

---

## 🚀 Implemented Services  

### 🔹 Networking & Firewall  
- Configured static IPs and hostnames for router, server, and clients.  
- Enabled IP forwarding and NAT (masquerading) on the router.  
- Set up firewalls with **nftables** (default deny, allow only required services).  

### 🔹 DNS (Bind9)  
- Forward and reverse lookup zones.  
- Zone configuration and validation (`named-checkzone`, `named-checkconf`).  
- Clients configured to use DNS server.  

### 🔹 NIS (Network Information Service)  
- Centralized authentication with `ypserv` and `ypbind`.  
- Configured `/etc/nsswitch.conf` for passwd, group, and shadow.  
- Verified with `ypcat` and `ypwhich`.  

### 🔹 NFS (Network File System)  
- Exported `/home` and `/usr/local` from server to clients.  
- Correct export rights (rw, sync, root_squash).  
- Clients mounted NFS shares via `/etc/fstab` and automount.  

### 🔹 NTP (Network Time Protocol)  
- Server synchronized with `se.pool.ntp.org`.  
- Router and clients synced with server.  
- Verified using `ntpq`, `ntpstat`, and time offset checks.  

### 🔹 User Management  
- Automated **user creation** with Python (`script.py`):  
  - Generates usernames & passwords.  
  - Adds users with home directories via NFS.  
  - Updates NIS maps automatically.  

---

## 🧪 Testing  

Each service was validated with **Python-based integration tests**:  

- **`NET_test.py`** → Network config, IPs, gateways, firewalls.  
- **`DNS_test.py`** → Forward/reverse lookups, zone checks.  
- **`NIS_test.py`** → Domain, ypserv/ypbind, nsswitch configs.  
- **`NFS_test.py`** → Exports, mount points, fstab, automount.  
- **`NTP_test.py`** → Configs, time sync status, latency checks.  

All tests use **SSH remote commands** to verify live configurations.  

---


