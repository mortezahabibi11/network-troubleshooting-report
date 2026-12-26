# Network Troubleshooting Report (Kali Linux VM — VPN vs. No VPN)

- **Date:** `2026-12-26`
- **Environment:** Kali Linux inside VMware (`NAT` networking mode)
- **Tools used:** `ip`, `ping`, `nslookup`, `curl`, `traceroute`
- **Final Status:** `Resolved / Explained`

---

## 1. Environment & Topology

| Item | Value |
| :--- | :--- |
| Guest OS | Kali Linux |
| Virtualization | VMware (NAT mode) |
| Active Interface | `eth0` (`UP`) |
| VM IPv4 Address | `192.168.243.128/24` (DHCP) |
| Default Gateway & DNS | `192.168.243.2` (VMware NAT Gateway) |

```mermaid
flowchart LR
    VM["Kali Linux VM (eth0)\n192.168.243.128/24"] --> GW["VMware NAT Gateway\n192.168.243.2"]
    GW --> HOST["Host Machine\n(VPN ON / OFF)"]
    HOST --> NET["Internet / DNS"]
```

---

## 2. Problem Statement

While connected to the internet through a host-side VPN, websites loaded normally inside the Kali Linux VM, but **`ping 8.8.8.8` and `ping 1.1.1.1` returned 100% packet loss**.

The goal of this report is to verify each layer of connectivity step by step, compare behavior **with the VPN enabled** vs. **without the VPN**, and identify why the results differed.

---

## 3. Baseline Checks (Interface, IP & Gateway)

### Step 1: Check the IP Address
**Question:** Is the network interface up, and does it have a valid IP address?

```bash
ip addr
```

**Output (MAC and link-local IPv6 redacted):**
```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 00:0c:29:xx:xx:xx brd ff:ff:ff:ff:ff:ff
    inet 192.168.243.128/24 brd 192.168.243.255 scope global dynamic noprefixroute eth0
       valid_lft 1563sec preferred_lft 1563sec
    inet6 fe80::xxxx:xxxx:xxxx:xxxx/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```

**Finding:** `eth0` is `UP` and holds a valid DHCP lease (`192.168.243.128/24`). The `00:0c:29` prefix confirms a VMware virtual NIC.

---

### Step 2: Find and Test the Default Gateway
**Question:** Where is the default gateway, and can the VM reach it?

```bash
ip route
ping -c 4 192.168.243.2
```

**Output:**
```text
default via 192.168.243.2 dev eth0 proto dhcp src 192.168.243.128 metric 100 
192.168.243.0/24 dev eth0 proto kernel scope link src 192.168.243.128 metric 100 
```

```text
PING 192.168.243.2 (192.168.243.2) 56(84) bytes of data.
64 bytes from 192.168.243.2: icmp_seq=1 ttl=128 time=0.577 ms
64 bytes from 192.168.243.2: icmp_seq=2 ttl=128 time=0.167 ms
64 bytes from 192.168.243.2: icmp_seq=3 ttl=128 time=0.275 ms
64 bytes from 192.168.243.2: icmp_seq=4 ttl=128 time=0.251 ms

--- 192.168.243.2 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3077ms
rtt min/avg/max/mdev = 0.167/0.317/0.577/0.155 ms
```

**Finding:** Local connectivity between the VM and the VMware NAT gateway (`192.168.243.2`) works with `0%` packet loss and sub-millisecond latency (`0.317 ms` average).

---

## 4. Scenario A — With Host VPN Enabled

### Step 3: Test Connectivity by IP (ICMP) vs. HTTPS (TCP)

```bash
ping -c 4 8.8.8.8
ping -c 4 1.1.1.1
```

**Output:**
```text
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.

--- 8.8.8.8 ping statistics ---
4 packets transmitted, 0 received, 100% packet loss, time 3064ms
```

```text
PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.

--- 1.1.1.1 ping statistics ---
4 packets transmitted, 0 received, 100% packet loss, time 3060ms
```

To verify whether internet access was actually broken or only ICMP was failing, I tested HTTPS directly:

```bash
curl -I https://google.com
```

**Output:**
```text
HTTP/2 301 
location: https://www.google.com/
content-type: text/html; charset=UTF-8
date: Sat, 26 Dec 2026 15:05:51 GMT
expires: Mon, 25 Jan 2027 15:05:51 GMT
cache-control: public, max-age=2592000
server: gws
content-length: 220
x-xss-protection: 0
x-frame-options: SAMEORIGIN
alt-svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000
```

**Finding:** Both `8.8.8.8` and `1.1.1.1` showed **100% ICMP packet loss**, yet `curl -I https://google.com` returned **`HTTP/2 301`**. Raw internet access over TCP/HTTPS was working fine.

---

### Step 4: Test DNS Resolution

```bash
nslookup google.com
```

**Output:**
```text
Server:         192.168.243.2
Address:        192.168.243.2#53

Non-authoritative answer:
Name:   google.com
Address: 198.18.0.175
```

**Finding:** Instead of returning a normal Google public IP, DNS returned **`198.18.0.175`**. The `198.18.0.0/15` block is reserved for benchmarking (RFC 2544) and is commonly used as a **Fake-IP range** by TUN-mode VPNs/proxies so they can map domain names to synthetic local IPs and intercept web traffic.

---

### Step 5: Trace the Path

```bash
traceroute 8.8.8.8
```

**Output:**
```text
traceroute to 8.8.8.8 (8.8.8.8), 30 hops max, 60 byte packets
 1  192.168.243.2 (192.168.243.2)  1.102 ms  0.808 ms  0.733 ms
 2  * * *
 3  * * *
 ...
30  * * *
```

*(Repeated `* * *` lines from hops 3 to 30 truncated for readability.)*

**Finding:** Only hop 1 (`192.168.243.2`, the VMware NAT gateway) responded; all subsequent hops timed out.

---

## 5. Scenario B — Without VPN (Comparison Test)

To confirm the host VPN was causing the ICMP drops and the `198.18.0.175` DNS response, I disconnected the VPN and repeated the same three external checks.

### Step 3 (No VPN): Ping `8.8.8.8`

```bash
ping -c 4 8.8.8.8
```

**Output:**
```text
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=128 time=152 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=128 time=146 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=128 time=155 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=128 time=144 ms

--- 8.8.8.8 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
rtt min/avg/max/mdev = 144.307/149.185/155.021/4.328 ms
```

**Finding:** Immediately returned **0% packet loss** (~149 ms average RTT). Notice `ttl=128`, which reflects the VMware host-side NAT engine proxying the reply from Windows.

---

### Step 4 (No VPN): DNS Lookup

```bash
nslookup google.com
```

**Output:**
```text
Server:         192.168.243.2
Address:        192.168.243.2#53

Non-authoritative answer:
Name:   google.com
Address: 216.239.38.120
Name:   google.com
Address: 2001:4860:4802:32::78
```

**Finding:** DNS returned real public Google addresses (`216.239.38.120` IPv4 and `2001:4860:4802:32::78` IPv6) instead of `198.18.0.175`.

---

### Step 5 (No VPN): Trace the Path

```bash
traceroute 8.8.8.8
```

**Output:**
```text
traceroute to 8.8.8.8 (8.8.8.8), 30 hops max, 60 byte packets
 1  192.168.243.2 (192.168.243.2)  0.219 ms  0.176 ms  0.075 ms
 2  * * *
 3  * * *
 ...
30  * * *
```

*(Repeated `* * *` lines from hops 3 to 30 truncated for readability.)*

**Finding:** Even without the VPN, `traceroute` still stopped displaying hops after `192.168.243.2`. This indicates the behavior is caused by **VMware NAT** not returning intermediate hop TTL-exceeded replies for Linux's default UDP `traceroute` probes — not by the VPN.

---

## 6. Side-by-Side Comparison

| Check | With Host VPN | Without VPN | What It Proves |
| :--- | :--- | :--- | :--- |
| `ip addr` | `192.168.243.128/24` | Same | VM interface & DHCP are healthy |
| `ping 192.168.243.2` | 0% loss (`0.317 ms`) | Same | Local VM-to-Gateway link is healthy |
| `ping 8.8.8.8` | **100% loss** | **0% loss (`149 ms`)** | Host VPN drops/blocks ICMP |
| `ping 1.1.1.1` | **100% loss** | Not needed (8.8.8.8 worked) | Issue affects ICMP generally, not only `8.8.8.8` |
| `curl -I https://google.com` | **`HTTP/2 301`** | Works | TCP/HTTPS works even when ICMP fails |
| `nslookup google.com` | **`198.18.0.175`** | **`216.239.38.120` + IPv6** | Host VPN uses Fake-IP DNS interception |
| `traceroute 8.8.8.8` | Hop 1 only, then `* * *` | Hop 1 only, then `* * *` | VMware NAT hides intermediate UDP traceroute hops |

---

## 7. Root Cause & Key Takeaways

1. **Why `ping` failed with the VPN on:** The VM's IP, gateway, and HTTPS traffic were all healthy. The host VPN dropped or did not route raw ICMP echo requests (`ping`), which is why disabling the VPN immediately restored `ping 8.8.8.8` with 0% loss.
2. **Why `nslookup` showed `198.18.0.175`:** The VPN appears to use a Fake-IP DNS mode (from the `198.18.0.0/15` benchmark range) so it can intercept domain-based traffic and forward it through the tunnel. Disconnecting the VPN immediately restored real Google IPv4/IPv6 records.
3. **Why `traceroute` showed `* * *` in both tests:** Because both VPN-on and VPN-off tests showed the exact same pattern (only hop 1 `192.168.243.2`), the hidden hops are a limitation of **VMware NAT** handling default UDP `traceroute` probes, not an internet outage.

---

## 8. Small Troubleshooting Note (CLI Syntax)

When running commands copied from templates, placeholder angle brackets like `<gateway>` must be replaced **without** the brackets — otherwise `zsh` treats `<` and `>` as shell redirection operators (`zsh: parse error near '\n'`). The correct form is `ping -c 4 192.168.243.2`.

---

## 9. Next Steps (Optional)

- Compare `traceroute` inside the VM in **Bridged** mode vs. **NAT** mode to see intermediate hops appear.
- Test ICMP vs. TCP traceroute (`traceroute -I` or `traceroute -T`) or run `tracert 8.8.8.8` from the host machine.
- Add before/after screenshots to the `screenshots/` folder.
