All of the MidoNet projects maintain their bugs in JIRA:

* [MidoNet Agent and MidoNet API Bugs](https://midonet.atlassian.net/secure/Dashboard.jspa)
* [MidoNet Client Bugs](https://midonet.atlassian.net/secure/Dashboard.jspa)
* [Neutron Plugin Bugs](https://midonet.atlassian.net/secure/Dashboard.jspa)
* [Midostack Bugs](https://midonet.atlassian.net/secure/Dashboard.jspa)

## Reporting a Bug
Before reporting a bug, browse through JIRA to make sure it has not been submitted already.

To report a bug, create a new JIRA issue on the appropriate project.  When you are not sure which project the bug applies to, file it against the highest layer in which the problematic behavior is known to occur. That project's maintainer will investigate and move the ticket to the appropriate project.

Choose the appropriate priority level based on the following guidelines:

* Blocker: Blocks development and/or testing work, production is stopped
* Critical: Crashes, loss of data, severe memory leak
* Major: Major loss of function
* Minor: Minor loss of function, or other problem where easy workaround is present
* Trivial: Cosmetic problem like misspelled words or misaligned text

Each new issue should include the following information:

* Version(s) of the OpenStack integration in which the problem was observed
* Version(s) of MidoNet in which the problem was observed
* Description of the problem
* Description of the environment
* How to reproduce
* Zookeeper data snapshot: You can use the zkdump tool to generate this file:
`$ zkdump -z <zk server ip:port> -p -o <output file name>`

* Relevant information about the deployment (number of nodes, IP addresses of the nodes, number of VMs)
* Known workarounds
* Whether restarting the service fixed the problem

In addition to the list above, the following information would be useful for MidoNet agent:

* Dump of the flows
* Tcpdump



## Bug Triage Process
Bug Triage meetings are scheduled bi-weekly and take place on the [[Mailing lists and Slack Chat|Communication#mailing-lists-and-slack-chat]].  The exact dates will be shared either in the Slack channel or the mailing list.


The process for the newly filed bugs:

1. Check if the bug was filed to the correct project.  Move to the appropriate project if necessary.
1. Check if this bug was filed before.  Close as duplicate if so.
1. Check whether all the fields were properly filled out, such as description and affected version(s).  If not, add a comment asking the submitter for more information.
1. Assign the proper priority to the issue.
1. Label as low-hanging-fruit if the bug fix could be handled by a new contributor

The process for the fixed bugs:

1. Check that the fixed version is correct.  Correct it if it is wrong.
1. Decide whether to back-port.
1. If it needs to be back-ported, keep the issue open. Otherwise, close the issue.
1. Check whether documentation is needed.  If needed, create a Task issue for documentation and refer to this ticket.
1. If user facing (user label); create a separate issue for automated testing of non regression
1. If non user facing; verify there is a link to CI with a successful run

The bugs are managed by Jean-François Joly.  He will lead the bug triage discussions and make the final decision on the priorities.

Bugs' list per component:
* Network Agent
  * [Unresolved](https://midonet.atlassian.net/issues/MNA-29?jql=project%20%3D%20MNA%20AND%20issuetype%20%3D%20Bug%20AND%20status%20in%20%28%22In%20Progress%22%2C%20Reopened%2C%20Proposed%2C%20Blocked%2C%20%22User%20Verification%22%2C%20%22Waiting%20For%20Reporter%22%29%20AND%20component%20in%20%28EMPTY%2C%20%22Network%20Agent%22%29)
  * [Solved](https://midonet.atlassian.net/issues/?jql=project%20%3D%20MNA%20AND%20issuetype%20%3D%20Bug%20AND%20status%20%3D%20Resolved%20AND%20component%20in%20%28EMPTY%2C%20%22Network%20Agent%22%29)
* Cluster
  * [Unresolved](https://midonet.atlassian.net/issues/?jql=project%20%3D%20MNA%20AND%20issuetype%20%3D%20Bug%20AND%20status%20in%20%28%22In%20Progress%22%2C%20Reopened%2C%20Proposed%2C%20Blocked%2C%20%22User%20Verification%22%2C%20%22Waiting%20For%20Reporter%22%29%20AND%20component%20in%20%28EMPTY%2C%20Cluster%29%20and%20priority%20not%20in%20%28Trivial%2Cminor%29)
  * [Solved](https://midonet.atlassian.net/issues/?jql=project%20%3D%20MNA%20AND%20issuetype%20%3D%20Bug%20AND%20status%20%3D%20Resolved%20AND%20component%20in%20%28EMPTY%2C%20cluster%29)
* API and Integration
  * [Unresolved](https://midonet.atlassian.net/issues/MNP-7?jql=%28%28project%3Dmna%20and%20%28component%3Dapi%20or%20component%20is%20EMPTY%29%29%20or%20project%20in%20%28%22MidoNet%20Client%22%2C%22MidoNet%20Docker%20Integration%22%2C%22MidoNet%20Neutron%20Plugin%22%2C%22Neutron%20Client%20Extended%22%2C%22Openstack%20Upstream%20Contribution%22%2C%22oVirt%20Upstream%20Contribution%22%29%29%20and%20type%20%3D%20Bug%20and%20status%20not%20in%20%28resolved%2C%20closed%2Cdone%29)
  * [Solved](https://midonet.atlassian.net/issues/MNP-21?jql=%28%28project%3Dmna%20and%20%28component%3Dapi%20or%20component%20is%20EMPTY%29%29%20or%20project%20in%20%28%22MidoNet%20Client%22%2C%22MidoNet%20Docker%20Integration%22%2C%22MidoNet%20Neutron%20Plugin%22%2C%22Neutron%20Client%20Extended%22%2C%22Openstack%20Upstream%20Contribution%22%2C%22oVirt%20Upstream%20Contribution%22%29%29%20and%20type%20%3D%20Bug%20and%20status%20in%20%28resolved%29)


## Fixing a Bug
Browse through the JIRA issues and select any that does not have anyone assigned.  Assign yourself to the ticket to claim it.

Bugs that are relatively fast and easy to fix can be found under the label [low hanging fruit](https://midonet.atlassian.net/browse/MNA-15?jql=labels%20%3D%20low-hanging-fruit).

Follow the [[development guideline|Coding Workflow]] to submit the fix.  Make sure to mention the JIRA ticket ID in the commit message so that the commit appears in the JIRA ticket.

For example:

`Fixes: MNA-100`

TODO: Bug Status
