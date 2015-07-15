## Overview of release
This is is the third release of MidoNet.

This release introduces: 
* VTEP active-passive support : MNA-53 : a physical host can now be connected to several switches for redundancy
* Agent's centralized configuration  : the configuration of the agent is now stored in the cluster, see the [man page](https://github.com/midonet/midonet/blob/ee69470d01a652ae9e4c6ad252ee6479da55e264/midolman/src/man/mn-conf.1.ronn) for more details
* BGP status details : MNA-65 : details of the BGP connection status can be viewed via the midonet-cli command

## Code packages

URL of the repositories:
* MidoNet : http://repo.midonet.org/midonet/v2015.03/
* OpenStack MidoNet plugin : http://repo.midonet.org/openstack-juno/
* Misc : http://repo.midonet.org/misc/


| Package                       | Version (Ubuntu)  |Version (Red Hat)      |
|:------------------------------|:------------------|:----------------------|
| python-midonetclient          | 2015.03           |2015.03-1              |
| quagga                        | 0.99.22.4-99mido1 |quagga-0.99.22.4-4.el7 |
| zkdump                        | 1.03              |1.03-1                 |
| zookeeper                     | 3.4.5-mido        |3.4.5-1                |
| midolman                      | 2015.03           |2015.03-1.0            |
| midonet-api                   | 2015.03           |2015.03-1.0            |
| python-neutron-plugin-midonet | 2014.2.2+1.0      |2014.2.2+1.0           |


## Recommended platforms
| Operating System | OpenStack | MidoNet         |
|:-----------------|:----------|:----------------|
| Ubuntu 14.04 LTS | Juno      | MidoNet 2015.03 |
| CentOS 7         | Juno      | MidoNet 2015.03 |

Those are the platform that were tested; MidoNet might work with other distributions or Openstack versions, we would love to hear your experience.

## Upgrade path
It is recommended to only attempt an upgrade from MidoNet 2015.01

Upgrades from nightly builds versions will most likely fail or leave the system in an incoherent state.

## Known issues

### MNA­-95

**Ref:**  [MNA­-95](https://midonet.atlassian.net/browse/MNA­-95)

**Symptoms:**   Agent will restart, dropping open connections and no traffic for about 30 seconds. 

**Conditions:**  Disconnect one of the Zookeeper nodes and update routes via BGP. 


### MNA­-137

**Ref:**  [MNA­-137](https://midonet.atlassian.net/browse/MNA-137)
 
**Symptoms:**  mm-dpctl dump returning an error. 

**Conditions:**   Run mm-dpctl --dump-dp midonet. 


### MNA­-222

**Ref:**  [MNA­-222](https://midonet.atlassian.net/browse/MNA­-222)

**Symptoms:**  Packets using 802.1p (and vlan=0) are dropped. 

**Conditions:**    Packet tagged with DSCP. 

**Workaround:**  defining the interface with VLAN tag 0.


### MNA­-263

**Ref:**  [MNA­-263](https://midonet.atlassian.net/browse/MNA­-263)

**Symptoms:**   Midolman does not properly delete flows. 

**Conditions:**     More than 1 simulation thread. 

**Workaround:**   Configure 1 simulation thread.


### MNP-112

**Ref:**  [MNP-112](https://midonet.atlassian.net/browse/MNP-112)

**Symptoms:**   LBaaS health monitoring not working when configured through horizon. 

**Conditions:**  Through horizon: Create a pool (no members necessary). Create a health monitor. Haproxy instance is not created in the MidoNet agent hosts.

**Workaround:**   Associate the health monitor with the pool manually through the neutron client (check and working).

```$ neutron lb-healthmonitor-associate [health_monitor_id] [pool_id]```
