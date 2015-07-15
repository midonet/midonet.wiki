## Overview of release
This is is the fourth release of MidoNet.

This release introduces:
* Support for OpenStack Kilo : MidoNet can be installed in conjunction with OpenStack Kilo or Juno versions.
* Improvements to the centralized configuration : [MNA-377](https://midonet.atlassian.net/browse/MNA-377)
* Watchdog process for the MidoNet host agent is now configurable : [MNA-376](https://midonet.atlassian.net/browse/MNA-376)
* Docker with OpenStack Nova : Openstack Kilo version introduces the support of MidoNet for Nova Docker.
* Puppet deployment : [Puppet modules](https://github.com/midonet/puppet-midonet) are available for MidoNet components.



## Code packages

URL of the repositories:
* MidoNet : http://repo.midonet.org/midonet/v2015.06/
* OpenStack MidoNet plugin 
  * Juno : http://repo.midonet.org/openstack-juno/
  * Kilo : http://repo.midonet.org/openstack-kilo/
* Misc : http://repo.midonet.org/misc/


| Package                       | Version (Ubuntu)   | Version (Red Hat)      |
|:------------------------------|:-------------------|:-----------------------|
| python-midonetclient          | 2015.06            | 2015.06-1              |
| quagga                        | 0.99.22.4-3ubuntu1 | quagga-0.99.22.4-4.el7 |
| zkdump                        | 1.03               | 1.03-1                 |
| zookeeper                     | 3.4.5+dfsg-1       | 3.4.5-1                |
| midolman                      | 2015.06            | 2015.06-1.0            |
| midonet-api                   | 2015.06            | 2015.06-1.0            |
| python-neutron-plugin-midonet | 2015.1.0           | 2015.1.0-1             |


## Recommended platforms
| Operating System | OpenStack | MidoNet         |
|:-----------------|:----------|:----------------|
| Ubuntu 14.04 LTS | Kilo      | MidoNet 2015.06 |
| CentOS 7         | Kilo      | MidoNet 2015.06 |
| Ubuntu 14.04 LTS | Juno      | MidoNet 2015.06 |
| CentOS 7         | Juno      | MidoNet 2015.06 |

Those are the platform that were tested; MidoNet might work with other distributions or Openstack versions, we would love to hear your experience.

## Upgrade path
It is recommended to only attempt an upgrade from MidoNet 2015.03

Upgrades from nightly builds versions will most likely fail or leave the system in an incoherent state.

## Fixed issues

See the complete list of solved issues in [MidoNet Jira](https://midonet.atlassian.net/issues/?jql=type%3Dbug%20and%20status%20in%20%28resolved%2Cclosed%29%20and%20fixVersion%20in%20%282015.06%29).

## Known issues

### MNA-603

**Ref:**  [MNA-603](https://midonet.atlassian.net/browse/MNA-603)

**Symptoms:**  Lower performances and higher memory consumption on the agents because all connections are tracked which means every connection will have flow state, that’s stored in memory of the participating agents.

**Conditions:**  Create a security group and generate traffic.
