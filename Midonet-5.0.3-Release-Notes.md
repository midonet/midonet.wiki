## Status

## Overview of the release
This is the fifth release of the MidoNet project.

The focus of this release is on network services as well as usability; many improvements and features are included, see the details in the Features section of the release notes. 

This version is a patch release including several bug fixes.

## Code packages

**Important Note: MidoNet now depends on Java 8.**

URL of the repositories:
* MidoNet : http://builds.midonet.org/midonet-5/
* OpenStack MidoNet plugin 
  * Kilo : http://builds.midonet.org/openstack-kilo/
  * Liberty : http://builds.midonet.org/openstack-liberty/
  * Misc : http://builds.midonet.org/misc/


| Package                       | Version (Ubuntu)    | Version (Red Hat)      |
|:------------------------------|:--------------------|:-----------------------|
| python-midonetclient          | 5.0.3               | 5.0.3-1.0              |
| quagga                        | 0.99.23.1-0midokura | 0.99.23-0.el7.midokura |
| zkdump                        | 1.05                | 1.05-1                 |
| zookeeper                     | 3.4.5+dfsg-1        | 3.4.5-1                |
| midolman                      | 5.0.3               | 5.0.3-1.0              |
| midonet-cluster               | 5.0.3               | 5.0.3-1.0              |
| python-neutron-plugin-midonet | 2015.1.4-1          | 2015.1.4-1             |
| openjdk-8-jre-headless        | 8u45-b14-1~14.04    | -                      |
| java-1.8.0-openjdk-headless   | -                   | 1.8.0.65-2.b17.el7_1   |

## Recommended platforms
| Operating System | OpenStack | MidoNet         |
|:-----------------|:----------|:----------------|
| Ubuntu 14.04 LTS | Kilo      | MidoNet 5.0.3   |
| CentOS 7         | Kilo      | MidoNet 5.0.3   |
| Ubuntu 14.04 LTS | Liberty   | MidoNet 5.0.3   |
| CentOS 7         | Liberty   | MidoNet 5.0.3   |

Those are the platforms that were tested; MidoNet might work with other distributions or Openstack versions, we would love to hear your experience.

## Feature list

See the details of MidoNet 5.0 features in the [5.0.0 release notes](https://github.com/midonet/midonet/wiki/MidoNet-5.0.0-Release-Notes).

MidoNet now supports Keystone V3, see [GerritHub](https://review.gerrithub.io/#/c/264175/).

## Known issues
See the [list of open bugs](https://midonet.atlassian.net/browse/MNA-1152?jql=project%20%3D%20MNA%20AND%20issuetype%20%3D%20Bug%20AND%20status%20in%20(%22In%20Progress%22%2C%20Reopened%2C%20Proposed%2C%20Blocked%2C%20%22User%20Verification%22%2C%20%22Waiting%20For%20Reporter%22)%20AND%20affectedVersion%20in%20(5.0.0%2C%205.0.1%2C%205.0.2%2C%205.0.3)) in Jira.

## Fixed issues
See the [list of fixed bugs](https://midonet.atlassian.net/browse/MNA-1149?jql=project%20%3D%20MNA%20AND%20issuetype%20%3D%20Bug%20AND%20status%20in%20(Resolved%2C%20Closed)%20AND%20fixVersion%20%3D%205.0.3%20AND%20labels%3Drelease-notes) in Jira.

## Milestones
| Date               | Milestone      |
|:-------------------|:---------------|
| July 22, 2016      | Release        |
