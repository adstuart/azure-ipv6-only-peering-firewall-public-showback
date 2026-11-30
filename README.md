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

## Reaching IPv4-only destinations with NAT64

The spoke `::/0` route still pointed to the dual-stack firewall. A NAT64-enabled Azure NAT Gateway StandardV2 was attached to `AzureFirewallSubnet`, not used as a route next hop. The NAT gateway had public IPv4 and IPv6 addresses. Clients connected to synthesized `64:ff9b::/96` destinations over IPv6.

| What we tested | Result |
|---|---|
| An exact destination IP network rule for one spoke | Two certificate-verified HTTPS requests reached an IPv4-only origin, which saw the NAT gateway's public IPv4. The other spoke was blocked. |
| Native IPv6 HTTPS alongside NAT64 | Worked from both spokes after a public IPv6 address was added to the NAT gateway. Direct IPv4 egress remained blocked. |
| A hostname-based application rule for the IPv4-only origin | The firewall matched the rule but denied the connection after its own DNS lookup returned no AAAA record. Client-side address synthesis alone was not enough. |

**When to use it:** This preview design covers native IPv6 HTTPS and demonstrated NAT64 for known destinations with IP-based firewall rules. Automatic DNS64 and hostname-based policy for translated traffic were not demonstrated. Workloads must initiate IPv6 connections; unchanged IPv4 traffic does not use this path. Azure Firewall must be dual-stack. The IPv6 preview does not support IPv6 DNAT, IDPS, explicit proxy, IP Groups, or Virtual WAN secured-hub firewalls.

References: [IPv6-only VNet peering](https://learn.microsoft.com/en-us/azure/virtual-network/configure-ipv6-only-vnet-peering), [Azure Firewall dual-stack preview](https://learn.microsoft.com/en-us/azure/firewall/deploy-dual-stack-firewall), [Azure user-defined routes](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview#user-defined-routes), and [Azure NAT Gateway NAT64](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-gateway-resource#nat64).
