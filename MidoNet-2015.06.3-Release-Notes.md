## Overview of release

This is a patch release.
See the details of 2015.06 in the [[MidoNet 2015.06 Release Notes|MidoNet 2015.06 Release Notes]].

## Code packages

URL of the repositories:
* MidoNet : http://repo.midonet.org/midonet/v2015.06/
* OpenStack MidoNet plugin 
  * Juno : http://repo.midonet.org/openstack-juno/
  * Kilo : http://repo.midonet.org/openstack-kilo/
* Misc : http://repo.midonet.org/misc/


| Package                       | Version (Ubuntu)   | Version (Red Hat)      |
|:------------------------------|:-------------------|:-----------------------|
| python-midonetclient          | 2015.06.3          | 2015.06.3-1            |
| quagga                        | 0.99.22.4-3ubuntu1 | quagga-0.99.22.4-4.el7 |
| zkdump                        | 1.03               | 1.03-1                 |
| zookeeper                     | 3.4.5+dfsg-1       | 3.4.5-1                |
| midolman                      | 2015.06.3          | 2015.06.3-1.0          |
| midonet-api                   | 2015.06.3          | 2015.06.3-1.0          |
| python-neutron-plugin-midonet | 2015.06.3          | 2015.06.3-1             |

## Fixed issues

See the complete list of solved issues in [MidoNet Jira](https://midonet.atlassian.net/browse/MNA-786?jql=statusCategory%20%3D%20done%20AND%20project%20%3D%20MidoNet%20AND%20fixVersion%20%3D%202015.06.3%20ORDER%20BY%20priority%20DESC%2C%20key%20ASC).

Note for a change of options in mm-dpctl:

Change short option in mm-dpctl datapath subcommand In order to avoid accidental deletion of datapath with confusion with dump option, change the short option to: - D for deletion, and - d for dump. 

https://github.com/midonet/midonet/commit/e608cdaf088d0672768d40cefffe1497f68582c2