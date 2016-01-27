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
| python-midonetclient          | 5.0.1               | 5.0.1-0.1              |
| quagga                        | 0.99.23.1-0midokura | 0.99.23-0.el7.midokura |
| zkdump                        | 1.03                | 1.03-1                 |
| zookeeper                     | 3.4.5+dfsg-1        | 3.4.5-1                |
| midolman                      | 5.0.1               | 5.0.1-0.1              |
| midonet-api                   | 5.0.1               | 5.0.1-0.1              |
| python-neutron-plugin-midonet | 2015.1.4            | 2015.1.4-1             |
| openjdk-8-jre-headless        | 8u45-b14-1~14.04    | -                      |
| java-1.8.0-openjdk-headless   | -                   | 1.8.0.65-2.b17.el7_1   |

## Recommended platforms
| Operating System | OpenStack | MidoNet         |
|:-----------------|:----------|:----------------|
| Ubuntu 14.04 LTS | Kilo      | MidoNet 5.0.1   |
| CentOS 7         | Kilo      | MidoNet 5.0.1   |
| Ubuntu 14.04 LTS | Liberty   | MidoNet 5.0.1   |
| CentOS 7         | Liberty   | MidoNet 5.0.1   |

Those are the platforms that were tested; MidoNet might work with other distributions or Openstack versions, we would love to hear your experience.

## Upgrade path
At time of release, there is no upgrade path from 2015.06 ; a fresh install is recommended.

An upgrade tool is worked on as part of MNA-199 and MNA-48.

## Feature list

See the details of MidoNet 5.0 features in the [5.0.0 release notes](https://github.com/midonet/midonet/wiki/MidoNet-5.0.0-Release-Notes).

## Known issues
See the [list of open bugs](https://midonet.atlassian.net/issues/?jql=project%20%3D%20MNA%20AND%20issuetype%20%3D%20Bug%20AND%20status%20in%20%28%22In%20Progress%22%2C%20Reopened%2C%20Proposed%2C%20Blocked%2C%20%22User%20Verification%22%2C%20%22Waiting%20For%20Reporter%22%29%20AND%20priority%20in%20%28Critical%2C%20Major%29%20AND%20affectedVersion%20%3D%205.0.1) in Jira.

## Fixed issues
See the [list of fixed bugs](https://midonet.atlassian.net/issues/?jql=statusCategory%20%3D%20done%20AND%20type%3Dbug%20and%20project%20%3D%20MidoNet%20AND%20fixVersion%20%3D%205.0.1%20ORDER%20BY%20priority%20DESC%2C%20key%20ASC) in Jira.

## Milestones
| Date               | Milestone      |
|:-------------------|:---------------|
| January 27, 2015   | Release        |
