# Linux VM Network Troubleshooting Report (VPN vs. No VPN)

A short, hands-on network troubleshooting project conducted inside a **Kali Linux VM (VMware NAT)**. Using only basic, manual Linux CLI commands, it compares network behavior **with a host VPN enabled** versus **without a VPN** — demonstrating a key real-world lesson: **a failed `ping` does not always mean the internet is down**.

## Key Findings

| Test | With Host VPN | Without VPN |
| :--- | :--- | :--- |
| Interface & IP (`ip addr`) | `eth0` UP — `192.168.243.128/24` | Same |
| Default Gateway (`ip route` + `ping`) | `192.168.243.2` reachable (0% loss) | Same |
| `ping -c 4 8.8.8.8` / `1.1.1.1` | 100% packet loss (ICMP blocked/dropped) | 0% loss (~149 ms avg) |
| `nslookup google.com` | `198.18.0.175` (Fake-IP benchmark range) | `216.239.38.120` (real Google IP) + IPv6 |
| `curl -I https://google.com` | `HTTP/2 301` (HTTPS works!) | Working |
| `traceroute 8.8.8.8` | Stops after hop 1 (`192.168.243.2`), `* * *` | Stops after hop 1 (`192.168.243.2`), `* * *` |

## What I Learned

1. **Follow a layered troubleshooting order:** IP -> Gateway -> Connectivity (IP & HTTPS) -> DNS -> Path.
2. **ICMP != Internet access:** When the host VPN was active, `ping` failed completely, but `curl -I https://google.com` returned `HTTP/2 301`.
3. **Fake-IP DNS explains weird IPs:** Receiving `198.18.0.175` (`198.18.0.0/15`, RFC 2544) instead of a public Google IP indicates a TUN/Fake-IP proxy or VPN mechanism on the host intercepting DNS.
4. **Virtual NAT limits `traceroute`:** Because the VM is behind VMware NAT, default UDP `traceroute` probes only show the NAT gateway (`192.168.243.2`) in both scenarios.

## Repository Structure

```text
network-troubleshooting-report/
├── README.md        # Summary of the project and key findings
├── report.md        # Full troubleshooting report with command outputs
├── screenshots/     # Optional before/after screenshots
└── topology/        # Optional topology diagrams
```

## Notes on Privacy

Before publishing, the VM's MAC address and link-local IPv6 address were redacted from the `ip addr` output. All remaining addresses are either private RFC 1918 NAT addresses (`192.168.243.x`), special-use/documentation space (`198.18.0.175`), or well-known public addresses (`8.8.8.8`, `1.1.1.1`, `216.239.38.120`).

## Push to GitHub

```bash
git init
git add .
git commit -m "Add Kali VM network troubleshooting report (VPN vs no VPN)"
git branch -M main
git remote add origin https://github.com/USERNAME/network-troubleshooting-report.git
git push -u origin main
```
