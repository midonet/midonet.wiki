## Agenda for the Meeting

Tuesday (6/23/2015) at 0800 UTC (16:00 JST, 9:00 CEST, 0:00 PDT)

* Status of Puppet Modules
* Status of JuJu Ubuntu Reviews
* Status of Fuel
* Open bugs
* Open Discussion

## Logs

```
 devvesa 9:27 AM
Hi all, sorry for being late. It is supposed to have the Deployment Tools meetings now (well, should started half hour ago..)
Who's here?
Sorry for being late. To reach the office has been a logistic nightmare (edited)
No one?
Well, this only can improve on future meetings :smile:

lucas 9:32 AM
o/

devvesa 9:32 AM
haha. Good morning Lucas
Ok. Let's recap the agenda and explain how things are going on, if somebody is interested on logs (edited)

Agenda: http://wiki.midonet.org/Deployment%20Tools%20Meetings
devvesa 9:35 AM
set the channel topic: *Status of Puppet Modules*

devvesa 9:35 AM Currently I am working on puppet-midonet
(http://github.com/midonet/puppet-midonet)
GitHub
midonet/puppet-midonet
Contribute to puppet-midonet development by creating an account on GitHub.
I am in conversations with Puppetlabs to get the module accepted
I moved from the test-kitchen module to the beaker
(http://github.com/puppetlabs/beaker) one
GitHub
puppetlabs/beaker
beaker - Puppet Acceptance Testing Harness
Puppet uses this framework for the acceptance tests

lucas 9:37 AM
cool

devvesa 9:38 AM And I am working on the tunnel-zones
task: https://midonet.atlassian.net/browse/MDT-22
After that, I'll work on the BGP one: https://midonet.atlassian.net/browse/MDT-23
That's more or less the status of the puppet modules

devvesa 9:40 AM
set the channel topic: Status of JuJu Ubuntu Reviews

lucas 9:40 AM
https://bugs.launchpad.net/charms/+bug/1453678
New charms for deploying midonet SDN.

devvesa 9:40 AM
What's the status, we still waiting for their review?

lucas 9:41 AM
we are tackling and testing them

devvesa 9:42 AM
Do you know the deadline?
(if there is a deadline)

lucas 9:42 AM
currently dunno

devvesa 9:43 AM
Ok. I think @toni will know. But he seems not to be connected
In meeting next week we can recap. Let's move on

devvesa 9:44 AM
set the channel topic: Status of Fuel

devvesa 9:44 AM
All yours, @lucas  :simple_smile:

lucas 9:45 AM
ok, so, last week I was able to “succesfully” complete a OSt deployment using fuel 6.0 and the fuel midonet plugin on a multinode environment over CentOS 6.5

devvesa 9:45 AM
wow, great

lucas 9:46 AM
I say “successfully” because fuel installed but many Midonet related services were not running

devvesa 9:46 AM
:disappointed:

lucas 9:46 AM
zk, Cs, lot of the configs...
but I could address them in post-deployment state to more or less fix them
but then I run into fuel slave memory issues
so this week I’m trying the deployments with more RAM in the slaves e.g. 4GB for the controller and 4GB for the compute
then, I’m working on the fuel midonet plugin test plan too
in order to get the plugin certification

devvesa 9:49 AM
Do you need something from me?

lucas 9:49 AM
not until we move to the new midonet manifests
thnx

devvesa 9:50 AM
Good. Because I feel like I don't have time to help you :smile:

lucas 9:50 AM
np

devvesa 9:50 AM
Thanks for the heads up,  @lucas

devvesa 9:50 AM
set the channel topic: Open Discussion and Q&A

devvesa 9:50 AM
I think @tomoe has something to ask

tomoe 9:51 AM
howdy
is our puppet tool ready for deploying with openstack kilo?

devvesa 9:52 AM
Hi @tomoe, not yet
It seems like official projects hasn't released yet the Kilo modules
https://github.com/openstack/puppet-neutron
GitHub
openstack/puppet-neutron
puppet-neutron - OpenStack Neutron Puppet Module
If you look at the tags
5.x.x are Juno
We'll have to wait

tomoe 9:53 AM
i see

devvesa 9:53 AM
Sorry for that :simple_smile: We can not do too much

tomoe 9:54 AM
thanks for the info
no worries
one stupid question

devvesa 9:54 AM Maybe it would be a good idea to develop something that builds the development
modules
instead of wait for releases

tomoe 9:54 AM
what’s the relationship between that oepnstack/puppet-neutron and ones from puppet lab?

devvesa 9:55 AM
Actually, we are able to remove our one
That's good news
Because openstack/puppet-neutron 5.0.0 didn't have the patch that configures the MidoNet plugin
But 5.1.0 has been released
https://github.com/openstack/puppet-neutron/blob/5.1.0/manifests/plugins/midonet.pp
and the midonet plugin is there
So I'll send a mail that will remove midonet/puppet-neutron
Is that your question?

tomoe 9:56 AM
actually, I can ask offline

devvesa 9:57 AM
haha. No please, do it here

tomoe 9:57 AM
it’s going to be a general question
and probablly will be long :smile:
so, the answer (we need to wait) is good enough for now
thanx

devvesa 9:58 AM Ok. Can it be your question which is the difference between openstack/puppet-neutron
and this one: https://forge.puppetlabs.com/puppetlabs/neutron

tomoe 9:58 AM
yeah
i might have asked before
but, i have a bad memory

devvesa 9:59 AM
that's easier to answer
openstack/puppet-neutron
is where the code lives
forge.puppetlabs.com is the package
repository
once you tag a module, you build it, and you push it in puppetforge
but puppetlabs fosters some modules
so this is why it is inside the 'puppetlabs' namespace
in puppetforge

tomoe 10:00 AM
ok
what about this one?
https://github.com/puppetlabs/puppetlabs-openstack
GitHub
puppetlabs/puppetlabs-openstack
puppetlabs-openstack - Puppet Labs Reference and Testing Deployment Module for OpenStack (master tracks Kilo)
it has some code inside

devvesa 10:01 AM this one groups all the openstack-*
in a single module
look at the dependencies
is the 'orchestrator' of the single service modules

tomoe 10:01 AM
is it like a wrapper project?

devvesa 10:01 AM
yes
but this one is not openstack official, this is a puppetlabs project
you can think of Fuel
as another wrapper project
and packstack
another one
but all of them are based on the same 'base' modules

tomoe 10:03 AM base modules are maintained by the community? under openstack
github org?

devvesa 10:03 AM
yes. since Liberty
they were on stackforge before

tomoe 10:03 AM
i see
i think i have a better idea now
thanks @devvesa !

devvesa 10:04 AM
:simple_smile:
we are out of time. Thanks @tomoe and @lucas
I'll create a log

lucas 10:04 AM
o/

devvesa 10:05 AM
@lucas will be the chairman of the next one :wink:
bye

tomoe 10:05 AM have a good day
```
