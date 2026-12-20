---
{"dg-publish":true,"dg-path":"Resources/Technitium DHCP on Huawei HG8145X6.md","permalink":"/resources/technitium-dhcp-on-huawei-hg-8145-x6/","tags":["technitium","dhcp","huawei","hg8145x6","cosmos","docker","port-forwarding"],"created":"2026-10-08","updated":"2026-10-08","dg-note-properties":{"type":["[[Notes/Article]]"],"topics":["[[Notes/Homelab]]"],"tags":["technitium","dhcp","huawei","hg8145x6","cosmos","docker","port-forwarding"],"created":"2026-10-08","modified":"2026-10-08","author":"Domagoj Zubac"}}
---


# Technitium as LAN DHCP + DNS behind a Huawei HG8145X6-10

The ISP swapped my ONT for a **Huawei HG8145X6-10**. I needed two things from it: hand out my own DNS server (Technitium, for split-horizon `kosto.top`) and port forwarding. The DNS part didn't go as planned: the router locks its DHCP DNS fields, so DHCP moved to Technitium instead.

## Network layout (end state)

| Role | Device | Address |
|---|---|---|
| Gateway / NAT / port forwarding | Huawei HG8145X6-10 | `192.168.0.1` |
| DNS + DHCP | Technitium (Docker, host network) on OMV / N100 | `192.168.0.12` (static) |
| Static infrastructure | manual IPs | `192.168.0.2–99` |
| DHCP clients | Technitium scope | `192.168.0.100–200` |
| Local domain | DHCP-registered hostnames | `*.home.arpa` |

## 1. Why the router couldn't do it

On the Huawei, the DNS settings for clients live in **LAN → DHCP Server**: *Primary DNS Server* / *Secondary DNS Server*.

On my ISP firmware, logged in as the non-admin `root` account, both fields were **greyed out**:

- Unticking *Enable DHCP Relay* is supposed to unlock them. It didn't, even after Apply + reload.
- The full admin account (`telecomadmin`-level) is held by the ISP.

With the fields empty, the Huawei hands out **itself** as DNS and proxies to the ISP resolvers. That bypasses Technitium and breaks split-horizon.

> [!note] Don't use a public secondary DNS
> Even when the fields are editable, a public resolver (`1.1.1.1`) as secondary is a mistake. Clients don't treat secondary as a strict fallback and will query it some of the time, so `kosto.top` intermittently resolves to the public address.

**Fix:** stop using the router for DHCP and let Technitium do it.

## 2. Technitium DHCP scope

**DHCP → Scopes → Add Scope**

| Field | Value | Why |
|---|---|---|
| Starting / Ending Address | `192.168.0.100` – `192.168.0.200` | keeps `.2–.99` free for static IPs |
| Subnet Mask | `255.255.255.0` | |
| Lease Time | 7 days | clients keep working for a while if the server is down |
| Ping Check | enabled (during migration) | old Huawei leases across `.2–.254` were still live |
| Domain Name | `home.arpa` | RFC 8375 home-network name; enables DHCP → DNS registration |
| DNS Updates | enabled | creates `hostname.home.arpa` A/PTR records |
| Router Address | `192.168.0.1` | the Huawei |
| DNS Servers | `192.168.0.12` **explicitly**, "Use This DNS Server" unticked | the checkbox can advertise a container-internal IP |

After saving, **enable the scope** in the Scopes list. Scopes are created disabled.

Then on the Huawei, untick **LAN → DHCP Server → Enable Primary DHCP Server** and Apply.

> [!warning] Never run both DHCP servers at once.

## 3. The actual problem: Docker bridge networking

First test from Windows:

```
Autoconfiguration IPv4 Address. . : 169.254.54.28(Preferred)
Default Gateway . . . . . . . . . :
```

`169.254.x` means **no DHCP server answered at all**. A bad scope option would still produce a lease.

Diagnostics on the server:

```bash
root@omv:~# sudo ss -ulpn | grep ':67 '
root@omv:~# docker inspect -f '{{.HostConfig.NetworkMode}}' Dns-server
cosmos-default-name-default
```

Nothing was listening on UDP 67 on the host, and the container was on a Cosmos bridge network. Two reasons this can't work:

1. **DHCP DISCOVER is a broadcast** (`0.0.0.0 → 255.255.255.255`). Docker port publishing is DNAT for unicast traffic aimed at the host, so broadcasts never get into a bridge network.
2. **Technitium only serves a scope that matches one of its own interfaces.** Inside the bridge its interface was `172.16.0.x`, so the `192.168.0.0/24` scope was silently ignored.

Fix: run the container with **host networking**.

## 4. Switching the container to host mode

### Pre-flight checks

Config must live on a volume, because changing the network mode recreates the container:

```bash
root@omv:~# docker inspect -f '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}' Dns-server
/home/docker/containers/volumes/config/_data -> /etc/dns
```

Backup anyway:

```bash
sudo tar czf /root/technitium-backup-$(date +%F).tgz -C /home/docker/containers/volumes/config/_data .
```

Port conflicts. In host mode Technitium binds directly on the host:

```bash
root@omv:~# sudo ss -ulpn | grep -E ':(53|67) '
UNCONN 0 0   0.0.0.0:53   0.0.0.0:*   users:(("docker-proxy",pid=3852563,fd=8))
UNCONN 0 0      [::]:53      [::]:*   users:(("docker-proxy",pid=3852570,fd=8))

root@omv:~# sudo ss -tlpn | grep -E ':(80|443|853) '
LISTEN 0 4096   *:80    *:*   users:(("cosmos",pid=965253,fd=26))
LISTEN 0 4096   *:443   *:*   users:(("cosmos",pid=965253,fd=27))
```

- Port 53 is only held by `docker-proxy` (the current container), so it's fine. There's no `systemd-resolved` stub on `127.0.0.53`; if there were, Technitium's `0.0.0.0:53` bind would fail.
- Cosmos runs natively and owns 80/443. In Technitium, check **Settings → Optional Protocols**: DNS-over-HTTPS/TLS must not be bound to 80/443. Otherwise Technitium and Cosmos race for the ports on every reboot.

### The switch (Cosmos)

**ServApps → Dns-server → Network**

- **Network Mode:** `cosmos-default-name-default` → `host`
- Clear the **Host port** values (they're ignored in host mode anyway)
- **Update Ports**

> [!note] "Connect" on the `host` network doesn't work
> Host networking is a mode the container is created with, not a network you attach to. Docker rejects `network connect` to `host`.

### Fix the reverse-proxy route

The `dns.kosto.top` route targeted `http://Dns-server:5380`, which resolves the container name on the Cosmos network. A host-networked container isn't on it anymore.

**URLs → dns.kosto.top**

- **Mode:** `ServApp - Docker Container` → **Proxy**
- **Target URL:** `http://192.168.0.12:5380` (or `http://127.0.0.1:5380`, since Cosmos runs on the host)

The Cosmos warning `DNS Check error: lookup dns.kosto.top on 1.1.1.1:53: no such host` is expected. The name only exists in the split-horizon zone, so the admin UI is LAN-only.

### Verify

```bash
root@omv:~# docker inspect -f '{{.HostConfig.NetworkMode}}' Dns-server
host

root@omv:~# sudo ss -ulpn | grep -E ':(53|67) '
UNCONN 0 0   192.168.0.12:53   0.0.0.0:*   users:(("dotnet",pid=1680240,fd=257))
UNCONN 0 0        0.0.0.0:53   0.0.0.0:*   users:(("dotnet",pid=1680240,fd=241))
UNCONN 0 0        0.0.0.0:67   0.0.0.0:*   users:(("dotnet",pid=1680240,fd=249))
UNCONN 0 0   192.168.0.12:67   0.0.0.0:*   users:(("dotnet",pid=1680240,fd=248))
UNCONN 0 0           [::]:53      [::]:*   users:(("dotnet",pid=1680240,fd=243))

root@omv:~# dig @192.168.0.12 kosto.top +short
192.168.0.12
```

`dotnet` (Technitium) now owns 53 and 67 directly. The `0.0.0.0:67` socket receives broadcast DISCOVERs; the interface-bound one is for replies.

## 5. Client check

```
Connection-specific DNS Suffix  . : home.arpa
IPv4 Address. . . . . . . . . . . : 192.168.0.101(Preferred)
Lease Expires . . . . . . . . . . : Thursday, 15 October 2026 20:39:28
Default Gateway . . . . . . . . . : 192.168.0.1
DHCP Server . . . . . . . . . . . : 192.168.0.12
DNS Servers . . . . . . . . . . . : 192.168.0.12
```

```powershell
Resolve-DnsName kosto.top            # A 192.168.0.12   (split-horizon)
Resolve-DnsName kosto-pc.home.arpa   # A 192.168.0.101  (DHCP DNS update, TTL 900)
Resolve-DnsName google.com           # upstream resolution
```

No IPv6 address on the Ethernet adapter, so the Huawei isn't pushing IPv6 DNS via RA/DHCPv6. If it did, clients would prefer it and bypass Technitium; check **LAN → DHCPv6 Server** if that ever changes.

## 6. Resilience

Technitium is now a single point of failure for the LAN.

- Restart policy: `docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' Dns-server` returns `unless-stopped`.
- The server itself must be **static** (it can't lease from itself at boot). Confirm there's no `dynamic` flag:
  ```bash
  root@omv:~# ip a show enp1s0 | grep 'inet '
      inet 192.168.0.12/24 brd 192.168.0.255 scope global enp1s0
  ```
- The 7-day lease means existing clients survive an outage. Only new devices fail to join.

### Fixed addresses for other devices

Use **reserved leases** in Technitium, not the Huawei's *DHCP Static IP* page, which does nothing now that its DHCP is off:

- **DHCP → Leases →** a lease's action menu **→ Convert To Reserved Lease**, or
- **DHCP → Scopes → Home → Reserved Leases → Add** (hostname, MAC, IP)

Reserved devices still register in `home.arpa`. Static-on-device (`.2–.99`) is reserved for infrastructure that must work without DHCP.

## 7. Port forwarding on the Huawei

Forwarding stays on the router, since it's the gateway.

1. **Rule out CGNAT.** Compare the INTERNET WAN IPv4 on **Status → WAN Information** with `curl -4 ifconfig.me`. If they differ, or the WAN IP is in `100.64.0.0/10`, forwarding can't work.
2. **Target must have a fixed IP**: static or reserved lease.
3. **Forward Rules → Port Mapping → New**
   - Type: User-defined, Enable: ticked, Mapping Name: anything
   - **WAN Name:** the `…INTERNET…` connection, not TR069/VOIP. Picking the wrong one is the usual reason a rule silently does nothing.
   - Internal Host: target IP
   - **Add** → protocol, internal port, external port → **Apply**
4. **Test from outside** (mobile data or a port checker). Hairpin NAT on these ONTs is unreliable; internally, split-horizon DNS already avoids it.

Services behind the Cloudflare tunnel need no forwards: the tunnel is outbound-only.
