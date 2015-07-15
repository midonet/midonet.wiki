## Overview of release

This is the second release of MidoNet.

This release introduces Megaflow support as well as basic metering capability (mm-meter).

## Code packages

URL of the repositories:
* MidoNet : http://repo.midonet.org/midonet/v2015.01/
* OpenStack MidoNet plugin : http://repo.midonet.org/openstack-juno/
* Misc : http://repo.midonet.org/misc/



| Package                       | Version (Ubuntu)  |Version (Red Hat)               |
|:------------------------------|:------------------|:-------------------------------|
| python-midonetclient          | 2015.01           |2015.01-1                       |
| quagga                        | 0.99.22.4-99mido1 |quagga-0.99.21-1.el6.midokura.1 |
| zkdump                        | 1.03              |1.03-1                          |
| zookeeper                     | 3.4.5-mido        |3.4.5-1                         |
| midolman                      | 2015.01           |2015.01-1.0                     |
| midonet-api                   | 2015.01           |2015.01-1.0                     |
| python-neutron-plugin-midonet | 2014.2+1.0-1      |2014.2+1.0-1                    |

## Recommended platforms
| Operating System           | OpenStack | MidoNet         |
|:---------------------------|:----------|:----------------|
| Ubuntu 14.04 LTS           | Juno      | MidoNet 2015.01 |
| Red Hat Enterprise Linux 7 | Juno      | MidoNet 2015.01 |

## Upgrade path
It is recommended to only attempt an upgrade from MidoNet 2014.11

Upgrades from nightly builds versions will most likely fail or leave the system in an incoherent state.

## Known issues

### MNA­-66 VxGW regression: Midolman fails to tunnel traffic to/from VTEPs
_**IMPORTANT ISSUE**_

**Ref:**  [MNA­-66](https://midonet.atlassian.net/browse/MNA­-66)

**Symptoms:**  Midolman is unable to tunnel traffic to/from a VTEP. 

**Conditions:**  Bind a network to a VTEP port/vlan pair, and try to send traffic through the vxgw. 

**Workaround:** None. Usage of the VTEP feature is impossible in this version. This is [fixed in the source](https://github.com/midonet/midonet/commit/19222300501340ea6d76fc55c2c30cf81c6dde40) and will be included in the **2015.02** release.

### MNA­-51 Cannot update external subnet configuration 
**Ref:**  [MNA­-51](https://midonet.atlassian.net/browse/MNA­-51)

**Symptoms:** The command doesn't take effect and gateway ip cannot be updated in Midonet. 

**Conditions:** ```neutron subnet-update {public_subnet_id} --gateway-ip {subnet_gateway_ip} ```   

**Workaround:** None.

### MNA­-15 MN log reports bgpd hello message doesn't match expected
**Ref:**  [MNA­-15](https://midonet.atlassian.net/browse/MNA­-15)

**Symptoms:** MidoNet log reports the incorrect version of bgpd:
```
2014.11.28 10:04:31.132 WARN  [midolman-actors.pinned-dispatcher-13] bgp-vty -  bgpd hello message doesn't match expected: "Hello, this is Quagga (version 0.99.22.4)." size: 42
```

**Workaround:** N/A, but this is only a warning message and does not affect the operation of MidoNet in any way.

## Fixed issues

### MNA-25 
**Ref:**  [MNA­-25](https://midonet.atlassian.net/browse/MNA­-25)

**Symptoms:** This debug message was seen in one MM agent after a reboot:

```
2014.12.05 12:01:24.278 DEBUG [upcall.read] netlink-conn--4177 -  Failed to get token; dropping packet
```

It repeated several times consecutively (around 10) and then stopped. After a while it appeared again and repeated again. The only way for it to stop was to restart MM agent.


**Conditions:** eth1 interface was updated in such a way that the endpoint became different than UNKNOWN and DATAPATH.

### MNA-29 
**Ref:**  [MNA­-29](https://midonet.atlassian.net/browse/MNA­-29)

**Symptoms:**  no exterior traffic flowing 

**Conditions:** midolman disconnected for some reason from at least one Zookeeper node

### MNA-26 
**Ref:**  [MNA­-26](https://midonet.atlassian.net/browse/MNA­-26)

**Symptoms:** Because there are dangling floating IPs, there are routes left hanging in the provider router.

**Conditions:**  Delete an external network with floating IPs associated.   Floating IPs are never deleted when their external network is deleted. 

### MNA-23 
**Ref:**  [MNA­-23](https://midonet.atlassian.net/browse/MNA­-23)

**Symptoms:**  fails to start neutron server 

**Conditions:**  Wrong install path inside midonet neutron plugin package 

### MNA-28 
**Ref:**  [MNA­-28](https://midonet.atlassian.net/browse/MNA­-28)

**Symptoms:**  Prevents VM from sending data to other VM's on other hypervisors. 

**Conditions:**  Use an underlay with MTU set to 9000 on all interfaces. 

### MN-3104 
**Symptoms:**  Only up to ~70 (random) datapart ports are created on midolman start. The rest are failing with timeout exception. This breaks OpenStack metadata service on ports failed in a such manner. 

**Conditions:**  Restart midolman on any host having a host > ~70 tap interfaces. 
