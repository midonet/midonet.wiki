
## Overview of release

This is the first release of MidoNet as Open Source Software.

The purpose of this release is to provide support for OpenStack Juno, as well as to improve the debugging experience thanks to the addition of a packet tracing configuration tool.

## Code packages

URL of the repositories:
* MidoNet: http://repo.midonet.org/midonet/v2014.11/
* OpenStack MidoNet plugin: http://repo.midonet.org/openstack-juno/
* Misc: http://repo.midonet.org/misc/



| Package                       | Version (Ubuntu)  | Version (Red Hat)               |
|:------------------------------|:------------------|:--------------------------------|
| python-midonetclient          | 2014.11           | 2014.11-1                       |
| quagga                        | 0.99.22.4-99mido1 | quagga-0.99.21-1.el6.midokura.1 |
| zkdump                        | 1.03              | 1.03-1                          |
| zookeeper                     | 3.4.5-mido        | 3.4.5-1                         |
| midolman                      | 2014.11           | 2014.11-1.0                     |
| midonet-api                   | 2014.11           | 2014.11-1.0                     |
| python-neutron-plugin-midonet | 2014.2+1.0-1      | 2014.2+1.0-1                    |

## Recommended platforms
| Operating System           | OpenStack | MidoNet         |
|:---------------------------|:----------|:----------------|
| Ubuntu 14.04 LTS           | Juno      | MidoNet 2014.11 |
| Red Hat Enterprise Linux 7 | Juno      | MidoNet 2014.11 |

## Known issues

### MNP-7 The repair_quotas_table only works with MySQL
**Conditions:** A MidoNet deployment in a Postgres environment fails. This happens because at startup MidoNet makes an SQL query to create the 'quotas' table, which is not compatible with non-MySQL backend engines. **This only happens in Icehouse.**

**Workaround:** Use MySQL as the Neutron DB.

### MNA­-15 MN log reports bgpd hello message doesn't match expected
**Symptoms:** MidoNet log reports the incorrect version of bgpd:
```
2014.11.28 10:04:31.132 WARN  [midolman-actors.pinned-dispatcher-13] bgp-vty -  bgpd hello message doesn't match expected: "Hello, this is Quagga (version 0.99.22.4)." size: 42
```

**Workaround:** N/A, but this is only a warning message and does not affect the operation of MidoNet in any way.

## Fixed issues

### MN-2801 Sequential objects in ZooKeeper prevent DB restore
**Symptoms:** When restoring a dump in !ZooKeeper, Midolman tries to insert objects sequentially, and the inserts collide with existing objects.

**Conditions:** Perform rollback of a MidoNet upgrade using the original !ZooKeeper dump. After the rollback no new objects can be created with the following error:

```
Wrapped by: org.midonet.midolman.state.StatePathExistsException: Zookeeper error occurred while adding a persistent sequential node at path /midonet/v1/gre: KeeperErrorCode = NodeExists for /midonet/v1/gre/
```

### MN-2931 Flow state conflicts
**Symptoms:** Two hosts can generate different flow state values for the same key.

**Conditions:** For example, two UDP packets sent in close succession that are routed to two different uplink ports. Their hosts will calculate and transfer different flow state values for the same key if they encounter a rule such as DNAT with a broad NAT target, or a load balancer.

### MNA-1 Failed to ping the gateway ip address
**Conditions:** See https://midonet.atlassian.net/browse/MNA-1 for the issue description.

### MN-2785 Insufficient state to process a port's outgoing filters when flooding
**Conditions:** When flooding a bridge a packet is tunneled to the egress host, which will then be responsible for applying the outgoing filters to each of its local ports in the port set.

**Solution:** This has been fixed by removing port sets. This means that flooding a bridge is now a list of individual to-port actions, which are processed at ingress individually.
