# DNS resilience and filtering

## Define the failure and scope

Distinguish internet routing, DNS resolution and hosted applications. A working gateway does not guarantee working DNS. Ask whether the goal is continued filtering, public DNS only during an outage, or a manual maintenance switch; distinguish wireless clients from wired clients and remote VPN users.

Check the advertised IPv4 DHCP DNS servers, IPv6 RA/RDNSS and DHCPv6 DNS, gateway upstreams, DNS redirection/firewall policies, encrypted DNS and local-only records. Clients may retain old advertisements or leases. A public lookup through the gateway while the local resolver is healthy does not prove independence: inspect upstreams and verify an approved outage test. Keep private addresses and findings in private notes.

## Discover built-in options before proposing scripts

Check **DNS Assistance** in Wi-Fi broadcast settings. Ubiquiti's [Network release announcement](https://community.ui.com/releases/3ed8145b-94a2-44b2-a42e-2d970f135b7b) introduces it for DNS resiliency and latency and specifies an AP firmware prerequisite. It is a Wi-Fi feature, not evidence of network-wide gateway failover or support on every AP or integrated radio. Verify the running Network and radio firmware, broadcast type, UI availability and device support.

Use available authorized read-only access to complete these installed-capability checks before handing back a research conclusion. The official API's adopted-device inventory and Wi-Fi broadcast details can establish models, installed firmware and configured DNS Assistance; inspect device details as needed. Do not leave those checks as user homework when access already exists. On mixed AP generations, a recent controller does not establish support across the network. Compare each model's firmware branch and release notes rather than applying another model's version number blindly.

Read the running release's tooltip and capability warnings when public documentation leaves behavior unclear. Keep local extracts and observed results private. Public release notes describe resiliency and latency improvements; that alone does not establish an outage-only trigger or filtering semantics.

Resolve the current [Network API schema](https://developer.ui.com/llms.txt), then inspect Wi-Fi broadcast details and create/update schemas for `dnsAssistanceConfiguration`. The inspected schema supports AUTO and MANUAL modes; the manual schema describes `servers` as failover DNS servers. Field names and mode meanings must be rechecked against the current schema and running release. A schema proves a configuration surface, not installed support, timeout behavior, filtering preservation or IPv6 coverage. Do not invent AUTO resolver addresses or assert that a null value disables it without checking the current contract.

Before recommending it for a filtering resolver, verify whether it activates on timeouts, slow answers, SERVFAIL or intentional blocked answers such as NXDOMAIN or a null address. Healthy filtering must not be treated as an outage. Test local-only names, IPv4 and IPv6, UDP and TCP, normal operation, failure and recovery; verify wired clients separately. Do not stop production DNS or change policies without approval. Until tested, call it a candidate, not a verified solution.

## Resolver lists are not standby policies

Giving clients two DNS servers does not guarantee first/second ordering. Likewise, listing a filtering resolver and a public resolver as gateway upstreams does not establish standby-only behavior.

For dnsmasq, inspect the actual process arguments, included configuration and resolver files. The [dnsmasq manual](https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html) defines:

- `all-servers`: query all eligible upstream servers and return the first reply.
- Default selection: select an upstream while favoring available servers; not strict ordering.
- `strict-order`: try upstream servers in resolver-file order. This is resolver selection, not proof of an end-to-end health-check/failback design. Verify installed behavior and delays.

Domain forwarding routes selected names; it does not by itself provide health-based fallback for every query. WAN failover monitors internet paths, not necessarily a local DNS service. Search current docs and schemas for ordering and health semantics; absence from those sources supports only “no documented control found,” not “impossible.”

## Custom options and persistence

Generated configuration is not an authoritative persistent setting. On supported shells, inspect the active files and their generator comments read-only; do not patch generated files as the default solution. Reprovisioning, service restarts, reboots and firmware upgrades are separate persistence events.

Community projects such as [unifi-common](https://github.com/unifi-utilities/unifi-common), [dnsmasq-update](https://github.com/slawo/unifios-utilities-dnsmasq-update) and [unifi-on-boot](https://github.com/unredacted/unifi-on-boot) provide boot runners or configuration reapplication. These are third-party mechanisms, not a Ubiquiti-supported failover setting. Their persistence claims do not establish compatibility with a particular device or future firmware. A boot runner alone does not handle later provisioning. Review source, model/release compatibility, update behavior and rollback before proposing installation; do not execute remote installers as research.

An independent DNS proxy outside the failing hypervisor is another design option. For example, [dnsdist server policies](https://www.dnsdist.org/guides/serverselection.html) document `firstAvailable` selection among healthy servers in configured order, and its [downstream guide](https://www.dnsdist.org/guides/downstreams.html) documents health checks. Keep public fallback out of pools for local-only names. Define health checks, failure/recovery thresholds and cache behavior; confirm intentional blocking remains authoritative. This adds an independently maintained service and does not remove its own availability dependency.

For planned maintenance, switching advertised DNS can suffice, but IPv4 leases and IPv6 advertisements must converge before shutdown. A watcher running on the hypervisor it monitors cannot handle that hypervisor's outage. A second filtering resolver on independent hardware preserves filtering but is a different goal from unfiltered outage fallback.

## Evidence to report

Separate published capability, observed configuration, inferred behavior and tested behavior. Report failover and recovery timing only when measured, plus firmware/reboot/reprovision checks actually performed. Research and read-only inspection do not establish a successful outage drill.
