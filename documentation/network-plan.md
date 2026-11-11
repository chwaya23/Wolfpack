# Network Plan - Wolfpack

## Network
| Parameter | Value |
|---|---|
| Address class | Private IPv4 |
| Network | 10.56.0.0/23 |
| Subnet mask | 255.255.254.0 |
| Usable range | 10.56.0.1 - 10.56.1.254 |
| Broadcast | 10.56.1.255 |
| Gateway | None (internal network) |
| Domain | wolfpack.test |
| Topology | Centralized client-server |
| Virtualization | VirtualBox |

## Hosts
| Host | OS | IP | FQDN |
|---|---|---|---|
| Server | Rocky Linux | 10.56.0.10 | server.wolfpack.test |
| Client | Ubuntu Linux | 10.56.0.20 | client.wolfpack.test |

## Services (Rocky server, 10.56.0.10)
| Service | Software | Hostname | Purpose |
|---|---|---|---|
| DNS | BIND | ns1.wolfpack.test | Name resolution |
| Email (send) | Postfix | mail.wolfpack.test | Sending and delivery |
| Email (retrieve) | Dovecot | mail.wolfpack.test | Mailbox access |
| Web | Apache (HTTPS) | www.wolfpack.test | Website |
| Database | MariaDB | db.wolfpack.test | Database hosting |

## Client applications (Ubuntu, 10.56.0.20)
| Application | Purpose | Connects to |
|---|---|---|
| DNS utilities (dig, nslookup) | Test name resolution | BIND |
| Thunderbird | Send and retrieve email | Postfix, Dovecot |
| Firefox | Browse the site over HTTPS | Apache |
| MariaDB client | Run SQL queries remotely | MariaDB server |

## Shared rules
- DNS server for both VMs: 10.56.0.10
- Everyone uses these names and IPs exactly
- No passwords, keys, or tokens in this repo
