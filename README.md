# Scenario 7: IPv6-only peering + Azure Firewall

**Same IPv4 address, different IPv6 policies on one firewall.** Two dual-stack spokes kept the same IPv4 ranges and workload IPv4 address. They used unique IPv6 prefixes to route outbound HTTPS through one dual-stack Azure Firewall, without an explicit proxy or a firewall in each spoke.

## Architecture overview

```mermaid
flowchart LR
    subgraph A["Spoke VNet A"]
        CA["Dual-stack workload<br/>Reusable IPv4 and unique IPv6 A"]
    end
    subgraph B["Spoke VNet B: same IPv4 range"]
        CB["Dual-stack workload<br/>Same IPv4 and unique IPv6 B"]
    end
    subgraph H["Shared hub"]
        FW["Dual-stack Azure Firewall Standard<br/>Private IPv6 next hop"]
    end
    CA -->|"IPv6-only peering"| FW
    CB -->|"IPv6-only peering"| FW
    FW -->|"Policy and shared public IPv6 SNAT"| I["IPv6-capable internet destination"]
```

Only IPv6 prefixes were exchanged over the peerings. Each workload subnet used an IPv6 default route (`::/0`) to the firewall's private IPv6 address and a separate IPv4 drop default (`0.0.0.0/0`). The spokes were not peered to one another.

## From VNet to Firewall policy and logs

```mermaid
flowchart TB
    A["Workload uses its unique IPv6 source"] --> R["Subnet ::/0 route selects hub firewall"]
    R --> P["Firewall matches the spoke's IPv6 source and destination hostname"]
    P -.-> L["Application-rule log: private IPv6 source and decision"]
    P -->|"Allowed: translate to the firewall's public IPv6"| I["IPv6 HTTPS origin"]
    I -->|"Reply"| F["Firewall reverses SNAT and returns traffic to that spoke"]
```

IPv6 distinguishes the spokes before Firewall performs public SNAT. The original, overlapping IPv4 addresses remain local to each spoke.

## Observed results

| Origin | `example.com` over IPv6 | `example.org` over IPv6 | Public IPv6 observed by the destination | Direct IPv4 HTTPS |
|---|---|---|---|---|
| VNet A | Allowed | Denied | Shared firewall IPv6 | Blocked |
| VNet B | Denied | Allowed | Shared firewall IPv6 | Blocked |

Both allowed requests returned a certificate-verified HTTP 200. A separate IPv6 source check confirmed that each spoke used the same public firewall IP. All six IPv6 application-rule records, including the two default denies, showed the originating workload's unique private IPv6 address.

**When to use it:** This is a preview result for IPv6-capable workloads and destinations, not a way to route unchanged IPv4 traffic through overlapping spokes. IPv4-only destinations would need a separate translation or egress design; NAT64 was not tested. Azure Firewall must be dual-stack for this design. The IPv6 preview does not support IPv6 DNAT, IDPS, explicit proxy, IP Groups, or Virtual WAN secured-hub firewalls.

References: [IPv6-only VNet peering](https://learn.microsoft.com/en-us/azure/virtual-network/configure-ipv6-only-vnet-peering), [Azure Firewall dual-stack preview](https://learn.microsoft.com/en-us/azure/firewall/deploy-dual-stack-firewall), and [Azure user-defined routes](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview#user-defined-routes).
