# Networking Fundamentals

## 1. Introduction

Computer networking enables devices and systems to communicate and exchange data.

Networking is essential in cloud computing, data centres, and DevOps infrastructure.

## 2. Basic Networking Concepts

| Concept | Description |
|---|---|
| IP Address | Identifies a device on a network |
| Subnet Mask | Defines the network and host portions of an IP address |
| Default Gateway | Routes traffic to other networks |
| DNS | Translates domain names into IP addresses |
| DHCP | Automatically assigns IP addresses |
| MAC Address | A unique hardware address assigned to a network interface |

## 3. Common Network Protocols

| Protocol | Purpose | Default Port |
|---|---|---|
| HTTP | Web communication | 80 |
| HTTPS | Secure web communication | 443 |
| SSH | Secure remote access | 22 |
| FTP | File transfer | 21 |
| DNS | Domain name resolution | 53 |
| DHCP | Dynamic IP address assignment | 67/68 |
| SMTP | Sending email | 25 |

## 4. Common Networking Commands

| Command | Description |
|---|---|
| `ip addr` | Displays network interfaces and IP addresses |
| `ip route` | Displays the routing table |
| `ping` | Tests network connectivity |
| `traceroute` | Displays the route packets take |
| `nslookup` | Queries DNS records |
| `dig` | Performs DNS lookups |
| `ss -tulnp` | Displays listening network ports |
| `curl` | Tests communication with URLs and APIs |

## 5. Network Troubleshooting

Common troubleshooting steps include:

1. Check the network interface status.
2. Verify the assigned IP address.
3. Check the default gateway.
4. Test connectivity using `ping`.
5. Verify DNS resolution.
6. Inspect listening ports and services.
7. Trace the network path when necessary.

## 6. Practical Learning

Understanding networking is important for troubleshooting connectivity issues, managing cloud infrastructure, configuring servers, and maintaining reliable DevOps environments.


## 7. Practical Network Troubleshooting Commands

### Check IP configuration
ip addr

### Display routing table
ip route

### Test connectivity to a gateway
ping 192.168.1.1

### Test DNS resolution
nslookup google.com

### Trace network path
traceroute google.com

### Check listening ports
ss -tulnp

### Test an HTTP endpoint
curl -I https://example.com

## 8. Practical Learning

These commands help network and DevOps engineers diagnose IP addressing, routing, DNS, connectivity, and service availability issues.
