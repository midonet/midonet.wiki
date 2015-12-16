**Heads-up: This meeting series has been cancelled.**

_The information below is for archive purposes only. See [[Meetings]] for currently scheduled meetings._

***

* When: Tuesdays, alternating between 0700 and 1500 UTC, duration 60 minutes
* Where: [[#meetings on Slack|Communication#mailing-lists-and-slack-chat]]
* Who: Everyone interested in MidoNet Deployment Tools: Puppet, JuJu, Ansible, Fuel.

## Agenda for the Next Meeting

Tuesday 29/9/2015 at 7:00 UTC (16:00 JST, 9:00 CEST, 00:00 PDT)

* Puppet Modules
* JuJu Ubuntu Reviews
* Fuel Plugin
* RDO Manager
* All-in-one Kilo + 2015.06
* Open Floor

## Previous Meeting Logs

* [[2015.08.25|Deployment Tools Meetings#2015-08-25]]
* [[2015.08.18|Deployment Tools Meetings#2015-08-18]]
* [[2015.07.28|Deployment Tools Meetings#2015-07-28]]
* [[2015.07.21|Deployment Tools Meetings#2015-07-21]]
* [[2015.07.07|Deployment Tools Meetings#2015-07-07]]
* [[2015.06.30|Deployment Tools Meetings#2015-06-30]]
* [[2015.06.23|Deployment Tools Meetings#2015-06-23]]

### 2015-06-23
#### Agenda for the Meeting
Tuesday (6/23/2015) at 0800 UTC (16:00 JST, 9:00 CEST, 0:00 PDT)

* Status of Puppet Modules
* Status of JuJu Ubuntu Reviews
* Status of Fuel
* Open bugs
* Open Discussion

#### Logs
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

### 2015-06-30
#### Agenda for the Meeting
Tuesday (6/30/2015) at 1500 UTC (00:00 JST, 17:00 CEST, 8:00 PDT)

* Status of Puppet Modules
* Status of JuJu Ubuntu Reviews
* Status of Fuel
* Open bugs
* Open Discussion

#### Logs
```
lucas [5:00 PM]
hi, who’s attending MidoNet Deployment tools meeting today?

aojeam [5:01 PM]
hi

devvesa [5:01 PM]
Hi!

red [5:01 PM]
watches :simple_smile:

lucas [5:02 PM]
hello everyone

lucas [5:02 PM]
@toni: not there?

lucas [5:02 PM]
let’s see the agenda for today

lucas [5:03 PM]
```Status of Puppet Modules
Status of JuJu Ubuntu Reviews
Status of Fuel
Open bugs
Open Discussion```

toni [5:03 PM]
I am

lucas [5:03 PM]
cool!

lucas [5:03 PM]
welcome

toni [5:03 PM]
I've been summoned

lucas [5:03 PM]
hehehe

lucas [5:03 PM]
so let’s go with the first item

lucas [5:03 PM]
Status of puppet modules

lucas [5:03 PM]
@devvesa: I think this is yours :wink:

devvesa [5:04 PM]
Yes. During last week I developed the `host_registration` (aka tunnel zones) for puppet-midonet (edited)

devvesa [5:04 PM]
https://github.com/midonet/puppet-midonet/commit/66e78c3509308437a512d20a31664dcbdee15b26

GitHub
Introduce host registration · midonet/puppet-midonet@66e78c3 · GitHub
This patch adds a new Puppet custom type to let puppet deployers to register one host to a MidoNet tunnel zone: midonet_host_registration {'host1' midonet_api_endpoint => '..', username ...

devvesa [5:05 PM]
I have to say that dealing with ruby is a nightmare :simple_smile:

toni [5:05 PM]
:simple_smile:

devvesa [5:05 PM]
I have had to do a provider type, with is not so easy stuff

lucas [5:05 PM]
you’ll soon have some help

devvesa [5:05 PM]
I hope so :simple_smile:

toni [5:06 PM]
@devvesa: are you working on it with gerrit or straight github?

devvesa [5:06 PM]
gerrit

devvesa [5:06 PM]
Since I am alone I accept my own patches

devvesa [5:06 PM]
needs collaborators

devvesa [5:06 PM]
There is this stuff to do yet:

toni [5:06 PM]
heh

devvesa [5:06 PM]
* provide the BGP more or less the same way

toni [5:06 PM]
bgp

toni [5:06 PM]
yes

toni [5:07 PM]
@devvesa: will you also make a module for configuring static gateway?

galo [5:07 PM]
hi I'm here

lucas [5:07 PM]
hi @galo

lucas [5:08 PM]
seems that @devvesa lost connectivity

devvesa [5:08 PM]
* deprecate `midonet-zookeeper` and use a third party library

devvesa [5:09 PM]
puppetlabs people recommended me this one: https://github.com/deric/puppet-zookeeper

GitHub
deric/puppet-zookeeper
puppet-zookeeper - Puppet module for managing Apache ZooKeeper

devvesa [5:09 PM]
and then, some minor stuff

devvesa [5:09 PM]
hi @galo

lucas [5:10 PM]
looks good @devvesa let’s move on

lucas [5:10 PM]
Status of JuJu Ubuntu Reviews

lucas [5:10 PM]
https://bugs.launchpad.net/charms/+bug/1453678
New charms for deploying midonet SDN.

lucas [5:11 PM]
@toni: what’s the status of our charms?

devvesa [5:11 PM]
yes. move on

toni [5:11 PM]
well, I updated the repos yesterday

toni [5:12 PM]
saw that there's a bunch of upstream changes

lucas [5:12 PM]
nice

toni [5:12 PM]
so I have to rebase

toni [5:12 PM]
yesterday I was unlucky reaching the juju people

lucas [5:12 PM]
in your your launchpad?

toni [5:12 PM]
so I'll go at it again tomorrow

toni [5:12 PM]
no, their repos

toni [5:12 PM]
for the changes to their charms

lucas [5:12 PM]
I see

lucas [5:13 PM]
so, it’s ongoing work, need feedback from the juju guys, right?

toni [5:13 PM]
yes

toni [5:13 PM]
I need a stable target

toni [5:13 PM]
then I'll port my patches

toni [5:13 PM]
and hopefully that will be the last time

lucas [5:14 PM]
I hope so too

lucas [5:14 PM]
so that’s it for the charms I guess?

lucas [5:15 PM]
so let’s move on

lucas [5:15 PM]
Status of Fuel

lucas [5:15 PM]
is the next topic

lucas [5:16 PM]
I was able to install fuel midonet plugin on fuel 6.0 after some pain, multinode without ha

lucas [5:16 PM]
last week fuel 6.1 was released

vdo [5:16 PM]
joined #meetings

lucas [5:16 PM]
and after some troubles I was able to install it in the previous environment where I was using fuel 6.0

lucas [5:17 PM]
the next steps are updating the existing fuel plugin made for fuel 6.0 to make it work under fuel 6.1

lucas [5:18 PM]
and additionally use our own midonet puppet modules instead the ones used in the current fuel plugin

lucas [5:18 PM]
any questions?

toni [5:19 PM]
so right now the plugin you tested is the one developed at mirantis, is that right?

lucas [5:19 PM]
exactly @toni

toni [5:19 PM]
and the target is that 6.1 will use our puppet modules?

lucas [5:19 PM]
yes

lucas [5:19 PM]
but maybe the first step is adapt what we have right now

lucas [5:20 PM]
it depends how much effort adapting the current vs changing to the new modules involves

toni [5:20 PM]
sure

lucas [5:20 PM]
ok, next item is Open bugs

lucas [5:21 PM]
I guess there’s no open bugs so far

lucas [5:21 PM]
so takes us to the open discussion

lucas [5:21 PM]
anyone wants to bring any topic related to Midonet Deployment tools?

lucas [5:23 PM]
nothing?

lucas [5:23 PM]
I guess we are done for today, short meeting

lucas [5:23 PM]
thanks to everyone for attending

lucas [5:24 PM]
I’ll be posting the minutes later

lucas [5:25 PM]
bye!

toni [5:25 PM]
thanks

toni [5:25 PM]
bye
```

### 2015-07-07
#### Agenda for the Meeting
Tuesday (7/7/2015) at 0700 UTC (16:00 JST, 9:00 CEST, 0:00 PDT)

* Puppet Modules
* JuJu Ubuntu Reviews
* Fuel Plugin
* Ansible
* Open Discussion

#### Logs
```
lucas [9:10 AM]
good morning, jaume had some issues, let’s get started

lucas [9:11 AM]
who is here for the 3rd Deployment tools meeting?

adjohn [9:11 AM]
Hallo!

lucas [9:11 AM]
hi @adjohn

vdo [9:12 AM]
Hi everyone

galo [9:12 AM]
hello vdo

vdo [9:12 AM]
I'm Abel Boldu btw (edited)

lucas [9:12 AM]
morning/evening everyone

lucas [9:12 AM]
let’s have a look to the agenda for today

lucas [9:12 AM]
```Puppet Modules
JuJu Ubuntu Reviews
Fuel Plugin
Ansible
Open Discussion```

lucas [9:13 AM]
we’ll start with ansible, is that ok with you @vdo ?

vdo [9:15 AM]
I have working Ansible deployments in some private repos, planning to publish them soon, using these modules which I contribute to : https://github.com/openstack-ansible-galaxy (edited)

vdo [9:15 AM]
We're currently adding kilo support

vdo [9:16 AM]
no ETA yet

lucas [9:16 AM]
ok

vdo [9:16 AM]
porobably for the v2.0 release

lucas [9:16 AM]
so around september

vdo [9:17 AM]
so they willl support 2.0 onwards

lucas [9:17 AM]
ok, let’s move to Juju Ubuntu Reviews

lucas [9:18 AM]
toni is not here but I know he has been working on Cassandra charm

lucas [9:18 AM]
that was giving an error when deploying it on a single node

galo [9:19 AM]
a cassandra error?

lucas [9:19 AM]
the cassandra charm

lucas [9:19 AM]
which is different from cassandra standalone

galo [9:19 AM]
ok

lucas [9:20 AM]
the charm as an installer has some configuration options which are flaky

lucas [9:20 AM]
but I think toni already found the issue

galo [9:21 AM]
ok, let me know if I can give a hand

lucas [9:21 AM]
thanks, I think it’s fine

lucas [9:23 AM]
I need to talk to @toni to have an ETA for the juju charms last review

lucas [9:23 AM]
let’s move on to Fuel

lucas [9:24 AM]
@devvesa: and I have been working on adapting the current fuel midonet plugin to the latest fuel release 6.1

lucas [9:25 AM]
https://review.openstack.org/#/q/project:stackforge/fuel-plugin-midonet,n,z

adjohn [9:25 AM]
Will that target both Ubuntu and Centos?

lucas [9:25 AM]
that’s the plan @adjohn

adjohn [9:25 AM]
Cool

lucas [9:25 AM]
but we are initially focusing on Ubuntu 14 + Juno

lucas [9:27 AM]
I know @devvesa has been able to define new roles for the zk nodes, we need to create similar ones for the Cs and gateway nodes which are not part of the vanilla fuel installer

lucas [9:29 AM]
then each node will apply the corresponding puppet manifests from our midonet module (edited)

lucas [9:29 AM]
https://forge.puppetlabs.com/midonet

toni [9:29 AM]
sorry I'm late

toni [9:30 AM]
I was with a customer till almost 3am

lucas [9:30 AM]
np @toni, good morning

toni [9:30 AM]
yes, it is Ubuntu + Juno

toni [9:30 AM]
finally yesterday I got an answer to my cassandra changes

toni [9:31 AM]
they apparently violate some config immutability rule (some of their configs for this charm also do and it's a deprecated charm), so I'll have to "fix" it (edited)

lucas [9:32 AM]
you are used to it :simple_smile:

toni [9:33 AM]
yes...

lucas [9:33 AM]
regarding the rest of mn charms, any new change or pending review?

toni [9:33 AM]
but I'm glad I found the one responsive guy

toni [9:33 AM]
well, I sorted out the branches

devvesa [9:34 AM]
Hi! Sorry I am late

toni [9:34 AM]
but needs work still

lucas [9:34 AM]
howdy @devvesa

lucas [9:35 AM]
nice @toni, any ETA on this?

lucas [9:35 AM]
which also includes me for testing, of course

toni [9:35 AM]
I'm still hoping to leave it all ready for review by the end of the week

toni [9:35 AM]
it makes it tighter

toni [9:35 AM]
the fact that I have to "fix" the cassandra charm

toni [9:36 AM]
but I'm hoping it is doable

toni [9:36 AM]
I'll probably need your help with your environment

toni [9:36 AM]
since I lost access to Marco's environment

lucas [9:36 AM]
yes, I saw I need to clean it a bit

toni [9:36 AM]
:wink:

devvesa [9:36 AM]
What happened with Marco's environment?

toni [9:37 AM]
I don't know, I guess some coworker of his tore it down

toni [9:37 AM]
I already notified him

toni [9:37 AM]
and he'll set it back up as soon as he can

toni [9:37 AM]
but he had some trip in US

devvesa [9:38 AM]
:confused:

lucas [9:39 AM]
I was adding an extra machine to our env, I hope with that we have enough to test a full deployment without depending on external resources

toni [9:40 AM]
did you make it auto start vms with `virsh`?

lucas [9:40 AM]
yes

lucas [9:41 AM]
ok, as @devvesa is already here let’s move back to puppet + fuel to have his update

devvesa [9:42 AM]
Current status on Puppet is : tunnel zones finished and tested

devvesa [9:42 AM]
BGP still needs to start

devvesa [9:42 AM]
And some minor stuff to do too

devvesa [9:43 AM]
On Fuel we are getting cruising speed I guess

devvesa [9:43 AM]
Lucas and I start to feel confident in environment, and yesterday I adapted the zookeeper+cassandra nodes

devvesa [9:43 AM]
I've been able to create a new role: (need to document this on the document we have to pass to Mirantis for certification)

devvesa [9:44 AM]
the `nsdb` one

devvesa [9:44 AM]
and right now I'll try how it works

devvesa [9:44 AM]
good news are most of the code in current plugin will be deleted

devvesa [9:44 AM]
we can mostly rely on our puppet module

devvesa [9:45 AM]
so the puppet manifests in the plugin will basically:

devvesa [9:45 AM]
* Get attributes from Fuel environment

devvesa [9:45 AM]
* Pass it to our puppet module

devvesa [9:46 AM]
The most critical part will be the controller: Fuel only considers `ml2` and  ` ovs` as plugins: https://github.com/stackforge/fuel-library/blob/stable/6.1/deployment/puppet/osnailyfacter/modular/openstack-network/openstack-network-controller.pp#L172-L180

GitHub
stackforge/fuel-library
fuel-library - Fuel Library

devvesa [9:47 AM]
and we'll need to hack it somehow. Maybe as they did (use `nova-network` and deploy neutron on our plugin)

devvesa [9:47 AM]
But I don't like it...

devvesa [9:47 AM]
We'll see

lucas [9:47 AM]
nope, and nova-network appear as deprecated already

red [9:47 AM]
patch fuel to consider other plugins?

lucas [9:47 AM]
and it will be removed in the next release of fuel so we better use something else

toni [9:48 AM]
nova-network?

devvesa [9:48 AM]
@red: this is the long term solution

devvesa [9:48 AM]
We should do it for Fuel 7.0

devvesa [9:48 AM]
Which will be released on September

red [9:48 AM]
see, that's why I hate long-term support! :wink:

devvesa [9:49 AM]
@toni: Yes, because Lucas found some errors when deploying Neutron with our plugin, right @lucas?

toni [9:49 AM]
the lack of rootwrap?

red [9:49 AM]
I guess ml2 support in MidoNet is coming too late to just go with that?

red [9:49 AM]
not sure what the timeline for fuel integration is :simple_smile:

devvesa [9:49 AM]
Yes: but still need to work upstream

lucas [9:50 AM]
yes @devvesa but this was on fuel 6.0, I guess it’s very different from 6.1

devvesa [9:50 AM]
As you can see in the code, @red, the agent is `ml2-ovs`

devvesa [9:50 AM]
So we collaborate upstream for `midonet` plugin or for `ml2` plugin and `midonet` agent

devvesa [9:51 AM]
But as I said, we can not consider this right now. Mirantis is expecting something to work in three weeks

devvesa [9:52 AM]
@lucas: they haven't released a fuel library (puppet manifests) in 6.1

devvesa [9:52 AM]
is the same puppet manifests than 6.0

red [9:52 AM]
I see :simple_smile:

devvesa [9:53 AM]
so the error will be the same

lucas [9:54 AM]
ah, ok, now I understand, yes, there was an error deploying our fuel plugin with neutron instead of nova-network regarding the openvswitch packages

lucas [9:55 AM]
we need to investigate that

devvesa [9:55 AM]
That's mostly the status

lucas [9:56 AM]
we have 4 minutes for open discussion

lucas [9:56 AM]
any quick topic?

devvesa [9:56 AM]
Well... Greece situation is quite controversial. Can we fix it in 4 minutes?

dmd [9:57 AM]
forgive and forget. free money for everyone.

dmd [9:57 AM]
:simple_smile:

toni [9:57 AM]
well said

devvesa [9:58 AM]
Fixed it then :simple_smile: (edited)

lucas [9:58 AM]
hahaha

devvesa [9:58 AM]
We can put in the release notes for next version

lucas [9:59 AM]
we’re done for today’s MidoNet deployment meeting

lucas [9:59 AM]
thanks everyone for attending

lucas [10:00 AM]
see you next Tuesday at 15:00 UTC

red [10:00 AM]
thanks everyone :simple_smile:

lucas [10:00 AM]
bye!

adjohn [10:00 AM]
Later!

devvesa [10:00 AM]
Thank you Lucas

toni [10:00 AM]
thanks

toni [10:00 AM]
bye

vdo [10:01 AM]
bye !

red [10:01 AM]
Don't forget we'll also have the Integrations Meeting in 7h, and the Community Council meeting in 8h :simple_smile:
```
### 2015-07-21
#### Agenda for the Meeting
Tuesday (7/21/2015) at 0700 UTC (16:00 JST, 9:00 CEST, 0:00 PDT)

* Status of Puppet Modules
* Status of JuJu Ubuntu Reviews
* Status of Fuel
* Open Discussion

#### Logs
```
Hi! Let's start the Deployment Tools Meeting

devvesa [9:01 AM]9:01
Who's here?

red [9:01 AM] 
:simple_smile:

devvesa [9:01 AM] 
You don't count: you are always here :simple_smile:

red [9:02 AM] 
:disappointed:

tomoe [9:02 AM] 
i am here

yamamoto [9:02 AM] 
i'm watching :simple_smile:

devvesa [9:02 AM] 
I feel like Lucas has more gathering power than me

devvesa [9:02 AM]
hi @tomoe and @yamamoto!

ryu [9:02 AM] 
hello

devvesa [9:02 AM] 
hi @ryu

devvesa [9:03 AM]
Ok. Let's start. Here's the agenda: https://github.com/midonet/midonet/wiki/Deployment-Tools-Meetings

GitHub
midonet/midonet
midonet - MidoNet is an Open Source network virtualization system for Openstack clouds

devvesa [9:03 AM]
I've removed the Ansible stuff till @vdo will decide to release it

devvesa [9:03 AM] 
set the channel topic: Deployment Tools Meeting - Puppet Modules

devvesa [9:04 AM] 
I would like to ask to @carmela how the stuff is going on, but she's not here

devvesa [9:04 AM]
He still working on the BGP/Uplink puppet type for our module

devvesa [9:04 AM]
https://review.gerrithub.io/#/c/239862/

devvesa [9:04 AM]
I review her

devvesa [9:04 AM]
patch still [WIP]

devvesa [9:05 AM]
Any question? (Hope be able to answer)

lucas [9:06 AM] 
sorry I’m late

devvesa [9:07 AM] 
Just in time Lucas

devvesa [9:07 AM]
:simple_smile:

galo [9:07 AM] 
hi

galo [9:07 AM]
one of my eyes is here :smile:

devvesa [9:07 AM] 
set the channel topic: Deployment Tools Meeting - JuJu Ubuntu Reviews

devvesa [9:08 AM] 
Since @toni is not here, I give you the token, @lucas

devvesa [9:08 AM]
hi @galo!

lucas [9:08 AM] 
so, we still need to polish some of the midonet charms

lucas [9:09 AM]
I’m still working on the bundle to automate a deployment of MidoNet in juju

devvesa [9:09 AM] 
Do Ubuntu people review the charms periodically? (edited)

lucas [9:10 AM] 
well I guess it’s more on demand

lucas [9:10 AM]
but I can’t really tell for sure

lucas [9:10 AM]
I still need to have a look to the autopilot stuff

lucas [9:11 AM]
I think that’s pretty much the state of juju

devvesa [9:11 AM] 
I see @toni online

devvesa [9:11 AM]
Let's wait if he can add anything to it

lucas [9:11 AM] 
oh, sure

toni [9:11 AM] 
I'm here

devvesa [9:12 AM] 
(I do not know what's autopilot :simple_smile: )

toni [9:13 AM] 
it's an added wizard from Canonical that automates the stuff using bundles on the background

devvesa [9:13 AM] 
automates the automation tool?

toni [9:14 AM] 
more or less

toni [9:14 AM]
It's turtles all the way down

toni [9:14 AM]
or automation, in this case

devvesa [9:15 AM] 
any deadline?

toni [9:15 AM] 
a week from now for the review

devvesa [9:17 AM] 
ok. perfect for the next meeting time :simple_smile:

devvesa [9:17 AM]
Next item

devvesa [9:17 AM] 
set the channel topic: Deployment Tools Meeting - Fuel Plugin

devvesa [9:18 AM] 
Things are going well. I've been able to deploy without problems a zookeeper+cassandra cluster role nodes

devvesa [9:18 AM]
Midonet agent runs without problems and Midonet API as well

devvesa [9:19 AM]
Hard part now is to be able to run Neutron + plugin

devvesa [9:19 AM]
in the controller node

devvesa [9:19 AM]
(BTW API in HA should run as well since I've been able to configure the HA-proxy for it)

devvesa [9:19 AM]
Fuel plugins only allows you to add stuff on pre-deployment and post-deployment

devvesa [9:20 AM]
that means that if we want to use neutron on the environment settings

devvesa [9:20 AM]
we have to do the following steps on post-deployment:

devvesa [9:20 AM]
* stop neutron

devvesa [9:20 AM]
* remove neutron data

devvesa [9:21 AM]
* stop ovs agents

devvesa [9:21 AM]
* reconfigure neutron

devvesa [9:21 AM]
* restore database

devvesa [9:21 AM]
* restart

devvesa [9:21 AM]
* stop ovs agents

devvesa [9:21 AM]
* reconfigure neutron

devvesa [9:21 AM]
* restore database

devvesa [9:21 AM]
(connection problems, sorry)

devvesa [9:21 AM]
that seems a lot of configuration steps

devvesa [9:22 AM]
but I've found opendaylight fuel plugin does it: https://github.com/stackforge/fuel-plugin-opendaylight

GitHub
stackforge/fuel-plugin-opendaylight
fuel-plugin-opendaylight - Fuel plugin for OpenDaylight integration

devvesa [9:22 AM]
so, copy-paste time and cross fingers :simple_smile:

devvesa [9:24 AM]
We should be able to test it properly next week and send it to Mirantis by the end of it

lucas [9:24 AM] 
sounds very good @devvesa

devvesa [9:24 AM] 
thanks :simple_smile:

devvesa [9:25 AM]
Well, that's all (edited)

devvesa [9:26 AM] 
set the channel topic: Deployment Tools Meeting - Open Floor

devvesa [9:26 AM] 
Any issue to raise? project to share? concern?

lucas [9:27 AM] 
mmm, a last question regarding both fuel and juju

tomoe [9:27 AM] 
@devvesa: i have one

lucas [9:27 AM] 
is the manager being include in both?

lucas [9:27 AM]
I mean the midonet-manager of course

devvesa [9:27 AM] 
@tomoe: tell me

tomoe [9:27 AM] 
will go after @lucas

devvesa [9:27 AM] 
@lucas: that's Midokura MEM

devvesa [9:28 AM]
Fuel plugin will deploy the OSS version of MidoNet

lucas [9:28 AM] 
it’s true

lucas [9:28 AM]
all yours @tomoe

tomoe [9:29 AM] 
cool. @devvesa, you may be able to guess, but any ideas on `kilo` support with puppet based tools?

tomoe [9:29 AM]
i have been repeating this questions :smile:

devvesa [9:29 AM] 
Oh! https://github.com/openstack/puppet-neutron/tree/6.0.0

GitHub
openstack/puppet-neutron
puppet-neutron - OpenStack Neutron Puppet Module

devvesa [9:30 AM]
They have released them

devvesa [9:30 AM]
I've just checked now

tomoe [9:30 AM] 
ok, so, it might work now

devvesa [9:30 AM] 
https://forge.puppetlabs.com/openstack/neutron

devvesa [9:31 AM]
It installs Kilo

devvesa [9:31 AM]
What it might work?

tomoe [9:31 AM] 
the whole kilo deployment

devvesa [9:32 AM] 
It depends of there is a released tool that orchestrates the modules

devvesa [9:32 AM]
https://forge.puppetlabs.com/puppetlabs/openstack

tomoe [9:32 AM] 
looking at here, http://wiki.midonet.org/MidoNet-allinone

tomoe [9:32 AM]
how can you select openstack version?

devvesa [9:33 AM] 
You can select it, but only versions released *before* this tool

tomoe [9:33 AM] 
searched for Juno, but cannot find a param or config for that.

devvesa [9:33 AM] 
You can not install Kilo on that one

devvesa [9:33 AM]
because relies on https://forge.puppetlabs.com/puppetlabs/openstack which still installs Juno

tomoe [9:34 AM] 
Damn, i see

tomoe [9:34 AM]
seems like it got closer to kilo, but not quite there.

devvesa [9:34 AM] 
No :simple_smile:

tomoe [9:34 AM] 
ok.

tomoe [9:34 AM]
thanks

tomoe [9:34 AM]
@devvesa:

devvesa [9:35 AM] 
We will still need to allocate some time to adapt our midonet-openstack once puppetlabs will release the kilo version

devvesa [9:35 AM]
of their orchestration tool

devvesa [9:38 AM]
that's all? we can finish it now

devvesa [9:41 AM]
ok. finish it!
```

### 2015-07-28
#### Agenda for the Meeting
Tuesday (28/7/2015) at 1500 UTC (00:00 JST, 17:00 CEST, 8:00 PDT)

* Puppet Modules
* Juju Ubuntu Reviews
* Fuel Plugin
* Open Floor

#### Logs
```
lucas [5:01 PM] 
who is here for the next exciting Deployment Tools Meeting @here ?

red [5:01 PM] 
can't say no to some excitement :smile:

devvesa [5:01 PM] 
o/

fernando [5:01 PM] 
o/

nazim [5:01 PM] 
o/

lucas [5:01 PM] 
c’mon!

techcet [5:02 PM] 
Hi

lucas [5:02 PM] 
hi!

lucas [5:02 PM]
agenda for today

lucas [5:02 PM]
```Puppet Modules
JuJu Ubuntu Reviews
Fuel Plugin
Open Floor```

lucas [5:03 PM]
Let’s get started with the Puppet modules

lucas [5:03 PM]
who’s that? :stuck_out_tongue:

carmela [5:04 PM] 
I’m still working on the BGP config, now on the unit tests

carmela [5:05 PM]
I hope to test it on thursday

toni [5:05 PM] 
Hi

carmela [5:05 PM] 
https://review.gerrithub.io/#/c/239862/

lucas [5:06 PM] 
ok, anything else on the puppet modules?

lucas [5:06 PM]
@devvesa: ?

devvesa [5:06 PM] 
No, once finished we will be able to release the module

lucas [5:07 PM] 
what about kilo modules?

devvesa [5:07 PM] 
This is another module. We will release the 2015.06 version of *MidoNet*

devvesa [5:08 PM]
Then, we will have to adapt the MidoNet openstack project: https://github.com/midonet/puppet-midonet_openstack

GitHub
midonet/puppet-midonet_openstack
Contribute to puppet-midonet_openstack development by creating an account on GitHub.

devvesa [5:08 PM]
to install MidoNet + Kilo

lucas [5:08 PM] 
excellent

devvesa [5:08 PM] 
actually, I've just created the JIRA issue

devvesa [5:08 PM]
https://midonet.atlassian.net/browse/MDT-31

lucas [5:09 PM] 
:ok_hand:

slackbot [5:09 PM] Only you can see this message
Hey! Looks like you just posted an emoji response. Did you know you can also react to messages directly with emojis? Click *Add a reaction* from the gear icon on any message to try it. You can also type `+:emoji_name:` or `cmd+shift+\` to react without leaving the comfort of your keyboard. Enjoy! :sparkles:

lucas [5:10 PM] 
let’s move to Juju reviews

lucas [5:10 PM]
@toni and myself

toni [5:10 PM] 
refactoring for getting rid of two charms

toni [5:10 PM] 
midonet-repository and mem-repository

toni [5:10 PM]
since the review said I should change it to use a config like `midonet-origin`

toni [5:11 PM]
splitting into separate bzr repos

toni [5:11 PM]
(I have set up a Juju team in launchpad)

toni [5:11 PM]
and moving the utils to a midonet-helpers repo

toni [5:11 PM]
that is synced from the different midonet charms

toni [5:11 PM]
(following the model they have)

lucas [5:11 PM] 
nice

lucas [5:12 PM]
what about setting the neutron-agents-midonet to be a subordinated charm of neutron-api?

lucas [5:13 PM]
and the neutron-api itself to support our plugin?

toni [5:13 PM] 
well, neutron-agents-midonet should be able to work on a separate machine

toni [5:13 PM]
just like their "gateway" charm does

lucas [5:14 PM] 
but now it complains about the midonet plugin if it is not installed on the same machine

lucas [5:15 PM]
I can show you offline, but as you mention the gateway

lucas [5:15 PM]
there was also a need for a midonet-gateway charm, right?

toni [5:15 PM] 
yes

toni [5:16 PM]
it is going to use the bgp puppet module once it is done

lucas [5:16 PM] 
perfect

galo [5:17 PM] 
hello

carmela [5:17 PM] 
@toni but didn’t you create that ‘jujuhell.py’ script for the same purpose?

toni [5:17 PM] 
@devvesa  did that (edited)

toni [5:17 PM]
I asked him pretty please to do it

toni [5:18 PM]
but I don't like that we have several equal code to maintain

carmela [5:18 PM] 
ah right, I always think it is yours because I think you uploaded it: https://midonet.slack.com/files/toni/F079SSS49/jujuhell_py.py

toni [5:18 PM] 
so I'll hold off doing anything for bgp gateways until we have a beautiful bgp production ready puppet module to reuse

lucas [5:19 PM] 
I started to have a look to landscape and autopilot but it looks that I can easily screw my whole juju env

lucas [5:19 PM]
and since I need to test the charms

lucas [5:19 PM]
I want first something working with plain juju

lucas [5:20 PM]
then add the autopilot on top

toni [5:20 PM] 
ok

toni [5:20 PM]
understood

techcet [5:20 PM] 
@lucas  @jan has some notes

techcet [5:20 PM]
Ping later

toni [5:21 PM] 
ok

lucas [5:21 PM] 
thanks @techcet will ask him, good to know

lucas [5:21 PM]
I think that’s it for the charms, anything to add @toni?

toni [5:22 PM] 
yes, that once I finish this I'm taking two days holidays

toni [5:22 PM]
xD

lucas [5:22 PM] 
you betcha

toni [5:22 PM] 
and if I don't I can just take a tantō and perform seppuku (edited)

carmela [5:23 PM] 
:joy:

lucas [5:23 PM] 
ok, let’s not get dramatic

lucas [5:23 PM]
I think @devvesa has good news for the next item

red [5:24 PM] 
you can only do that if your lord grants such @toni

lucas [5:24 PM] 
Fuel Plugin

toni [5:24 PM] 
damn, so I'll just bite off the tongue

toni [5:24 PM]
:stuck_out_tongue:

devvesa [5:24 PM] 
Hi

devvesa [5:24 PM] 
set the channel topic: Deployment Tools Meeting - Fuel

devvesa [5:24 PM] 
:smile:

devvesa [5:25 PM]
I've submit a huge patch today: https://review.openstack.org/#/c/203739/

devvesa [5:25 PM]
basically: it works.

techcet [5:25 PM] 
Yay!

devvesa [5:25 PM] 
I have had a problems with metadata, and @fernando has helped me a lot

devvesa [5:26 PM]
but using this patch and following the documentation, it works on Centos 6.5

devvesa [5:26 PM]
now I am working on testing on Ubuntu

devvesa [5:26 PM]
once Carmela will be done in her development, we'll only need to test the gateway role

devvesa [5:26 PM]
and submit to Mirantis

lucas [5:27 PM] 
so I will start with the OSTF tomorrow

lucas [5:27 PM]
the testing framework embedded in Fuel

lucas [5:27 PM]
to see if it really works @devvesa

lucas [5:28 PM]
and which is a requirement for the plugin certification

devvesa [5:28 PM] 
do you have the link of these requirements?

lucas [5:29 PM] 
it’s on the testplan

devvesa [5:30 PM] 
ok

devvesa [5:31 PM]
to me , that's all. I've also have had feedback from Irina (Mirantis) for improve the documentation

lucas [5:32 PM] 
ok, then let’s open floor

lucas [5:32 PM] 
set the channel topic: Deployment Tools Meeting - Open Floor

lucas [5:33 PM] 
nothing?

devvesa [5:33 PM] 
nothing from me

lucas [5:34 PM] 
seems we are done

lucas [5:35 PM]
thank you all for attending

lucas [5:35 PM]
and see you next week

toni [5:35 PM] 
thanks

devvesa [5:35 PM] 
Thanks @lucas!

toni [5:35 PM] 
have a nice day

lucas [5:35 PM] 
you too!

lucas [5:36 PM] 
set the channel topic: Midonet Meetings

techcet [5:36 PM] 
Thanks all!

red [5:36 PM] 
thanks everyone
```
### 2015-08-18
#### Meeting Agenda
Tuesday 18/8/2015 at 7:00 UTC (16:00 JST, 9:00 CEST, 00:00 PDT)

    Puppet Modules
    JuJu Ubuntu Reviews
    Fuel Plugin
    RDO Manager
    All-in-one Kilo + 2015.06
    Open Floor


#### Full logs
```
devvesa [8:55 AM] 
Hi! It will be a deployment tools meeting in 5'

devvesa [9:00 AM] 
set the channel topic: Deployment Tools Meeting

devvesa [9:00 AM] 
Anyone here??

devvesa [9:10 AM] 
...

devvesa [9:13 AM]
Ok, let's cancel the meeting since nobody is here.

toni [9:13 AM] 
I'm here

devvesa [9:13 AM] 
last minute!

toni [9:13 AM] 
Sorry for the delay

yantarou [9:14 AM] 
i'm also here, but just "listening" in the background..

devvesa [9:14 AM] 
Ok, then let's wait 5 more minutes to see if anyone else joining

devvesa [9:14 AM]
Hi Jan :simple_smile:

yantarou [9:15 AM] 
Hi!

devvesa [9:21 AM] 
Ok, let's start

devvesa [9:22 AM]
Meeting agenda is here: https://github.com/midonet/midonet/wiki/Deployment-Tools-Meetings

GitHub
midonet/midonet
midonet - MidoNet is an Open Source network virtualization system for Openstack clouds

devvesa [9:22 AM]
First topic is *Puppet Modules*

devvesa [9:22 AM] 
set the channel topic: Deployment Tools Meeting - *Puppet Modules*

toni [9:22 AM] 
Was the faraway fix merged?

devvesa [9:23 AM] 
I do not know. Let me check it

toni [9:23 AM] 
Ok

devvesa [9:23 AM] 
No. It was not.

toni [9:23 AM] 
Ok

devvesa [9:23 AM] 
I think there were problems on Jenkins yesterday

toni [9:24 AM] 
Ah

devvesa [9:25 AM] 
Background for listeners: @alexander found a bug that didn't allow you to create host_registration nor gateway

devvesa [9:25 AM] 
because a dependency on Faraday. Puppet agent does evaluate the provider before run puppet code, so there was no way to install Faraday (Ruby library)

devvesa [9:26 AM]
which is the responsible to call midonet-api to register the host and define the gateway

devvesa [9:26 AM]
We have solved it, and we'll push a bugfix version of Puppet module 2015.06 (today, I hope)

devvesa [9:27 AM]
That's the patch that fixes the bug: https://review.gerrithub.io/#/c/243450/

toni [9:27 AM] 
we are also trying to get the rubygems-faraday package in epel

devvesa [9:27 AM] 
right

toni [9:27 AM] 
so we don't rely on gem for the installation

toni [9:28 AM]
ubuntu already has it packaged, fedora too

toni [9:28 AM]
so it shouldn't be too difficult to get it in

devvesa [9:28 AM] 
How does this work? Do we need to wait until a new RH/EPEL release?

devvesa [9:28 AM]
or they keep adding packages all the time on their repos?

toni [9:29 AM] 
no

toni [9:29 AM]
inclusion in the EPEL repos is async

toni [9:29 AM]
to Fedora as well

devvesa [9:29 AM] 
great

devvesa [9:30 AM]
Another thing: I have crossed some mails with Richard Raseley from Puppetlabs

toni [9:30 AM] 
about?

devvesa [9:30 AM] 
We'll take conversations again to get the module approved by puppetlabs

toni [9:31 AM] 
ok

devvesa [9:31 AM] 
I think the big TODO from next module version (2015.09?) is get it approved

devvesa [9:31 AM]
Since main functionality is already done

toni [9:31 AM] 
what does that entail?

devvesa [9:31 AM] 
get module approved?

devvesa [9:32 AM]
it does guarantee that the module has the quality to be installed in production

toni [9:33 AM] 
no

toni [9:33 AM]
what are the steps :wink:

devvesa [9:33 AM] 
oh, just follow their indications about code conventions and module organization

devvesa [9:34 AM]
for instance, we have to remove the hiera_data dependency and use the ugly and typical ::param class and so on

devvesa [9:34 AM]
and then, ask to get approved

devvesa [9:34 AM]
https://forge.puppetlabs.com/approved

toni [9:35 AM] 
@devvesa: we'll not leave hiera as an option?

devvesa [9:35 AM] 
yes: we have to open a ticket in `tickets.puppetlabs.com`

toni [9:35 AM] 
(I say it because Juju depends on it)

devvesa [9:36 AM] 
we shouldn't: Hiera is always an option on orchestration manifests, but module should not define any hiera data

devvesa [9:36 AM]
so on JuJu you'll need to define all the hiera params, instead of define only the ones you are overriding

devvesa [9:36 AM]
I much prefer our current approach, because it is easier to orchestrate, but these are their rules

toni [9:37 AM] 
all of them?!

toni [9:37 AM]
God, is that inconvenient...

devvesa [9:37 AM] 
we can define default values

devvesa [9:38 AM]
on the puppet class

devvesa [9:38 AM]
depending on the underlay OS

devvesa [9:38 AM]
there are options, don't worry :simple_smile:

devvesa [9:38 AM]
but when it comes to hiera, we have to remove it

toni [9:39 AM] 
:confused:

toni [9:39 AM]
if we have to, we have to

toni [9:39 AM]
I guess

devvesa [9:40 AM] 
ok, let's move on

devvesa [9:40 AM] 
set the channel topic: Deployment Tools Meeting - *JuJu Ubuntu Reviews*

devvesa [9:40 AM] 
You have the token @toni

toni [9:41 AM] 
Yesterday we made good progress with Juju

toni [9:41 AM]
I spotted some configuration issue with the official charms

toni [9:41 AM]
and the deployment of the subordinates for midonet_agent worked

toni [9:42 AM]
there is pending an issue with midonet_api deployment

toni [9:42 AM]
that for some reason puppet failed to deploy

toni [9:42 AM]
despite the hiera configuration looking ok

toni [9:42 AM]
it may have been an accidental issue retrieving the gpg key for the repo

toni [9:42 AM]
I'll re-deploy

toni [9:43 AM]
once that works, we have to test the cloud it deployed

devvesa [9:43 AM] 
what kind of fail?

toni [9:43 AM] 
and submit

toni [9:43 AM]
2015-08-18 00:20:05 INFO host-relation-joined ^[[1;31mError: /Stage[main]/Main/Apt::Key[key]/Apt_key[key]/ensure: change from absent to present failed: Execution of '/usr/bin/apt-key adv --keyserver keyserver.ubuntu.com --recv-keys BC4E4E90DDA81C21396081CC67B38D3A054314CD' returned 2: Executing: gpg --ignore-time-conflict --no-options --no-default-keyring --homedir /tmp/tmp.uUB8Gpxllk --no-auto-check-trustdb --trust-model always --keyring /etc/apt/trusted.gpg --primary-keyring /etc/apt/trusted.gpg --keyserver keyserver.ubuntu.com --recv-keys BC4E4E90DDA81C21396081CC67B38D3A054314CD
2015-08-18 00:20:05 INFO host-relation-joined gpg: requesting key 054314CD from hkp server keyserver.ubuntu.com
2015-08-18 00:20:05 INFO host-relation-joined ?: keyserver.ubuntu.com: Connection refused

devvesa [9:44 AM] 
Oh, but that does not seem a puppet-midonet error, right? (edited)

toni [9:45 AM] 
```2015-08-17 22:56:23 INFO keystone-relation-changed The following NEW packages will be installed: 
2015-08-17 22:56:23 INFO keystone-relation-changed   midonet-api 
2015-08-17 22:56:23 INFO keystone-relation-changed 0 upgraded, 1 newly installed, 0 to remove and 9 not upgraded. 
2015-08-17 22:56:23 INFO keystone-relation-changed Need to get 67.3 MB of archives. 
2015-08-17 22:56:23 INFO keystone-relation-changed After this operation, 75.5 MB of additional disk space will be used. 
2015-08-17 22:56:23 INFO keystone-relation-changed WARNING: The following packages cannot be authenticated! 
2015-08-17 22:56:23 INFO keystone-relation-changed   midonet-api 
2015-08-17 22:56:23 INFO keystone-relation-changed E: There are problems and -y was used without --force-yes 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[mNotice: /Stage[main]/Midonet::Midonet_api::Run/File[/usr/share/midonet-api/WEB-INF/web.xml]: Dependency Package[midonet-api] has failures: true^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[1;31mWarning: /Stage[main]/Midonet::Midonet_api::Run/File[/usr/share/midonet-api/WEB-INF/web.xml]: Skipping because of failed dependencies^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[mNotice: /Stage[main]/Midonet::Midonet_api::Run/Tomcat::Instance[midonet-api]/Tomcat::Instance::Package[tomcat7]/Package[tomcat7]: Dependency Package[midonet-api] has failures: true^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[1;31mWarning: /Stage[main]/Midonet::Midonet_api::Run/Tomcat::Instance[midonet-api]/Tomcat::Instance::Package[tomcat7]/Package[tomcat7]: Skipping because of failed dependencies^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[mNotice: /Stage[main]/Midonet::Midonet_api::Run/Tomcat::Config::Server::Connector[HTTP/1.1]/Augeas[server-/var/lib/tomcat7-Catalina-connector-8080]: Dependency Package[midonet-api] has failures: true^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[1;31mWarning: /Stage[main]/Midonet::Midonet_api::Run/Tomcat::Config::Server::Connector[HTTP/1.1]/Augeas[server-/var/lib/tomcat7-Catalina-connector-8080]: Skipping because of failed dependencies^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[mNotice: /Stage[main]/Midonet::Midonet_api::Run/File[/etc/tomcat7/Catalina/localhost/midonet-api.xml]: Dependency Package[midonet-api] has failures: true^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[1;31mWarning: /Stage[main]/Midonet::Midonet_api::Run/File[/etc/tomcat7/Catalina/localhost/midonet-api.xml]: Skipping because of failed dependencies^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[mNotice: /Stage[main]/Midonet::Midonet_api::Run/Service[tomcat7]: Dependency Package[midonet-api] has failures: true^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[1;31mWarning: /Stage[main]/Midonet::Midonet_api::Run/Service[tomcat7]: Skipping because of failed dependencies^[[0m ```

toni [9:45 AM]
that part I do with puppet's apt

toni [9:45 AM]
this part is done by the puppet-midonet

devvesa [9:46 AM] 
yes, but the error comes from the key problem

toni [9:47 AM] 
yup

toni [9:47 AM]
I'll try to just re-deploy

devvesa [9:48 AM] 
ok. let me know if you need help

devvesa [9:48 AM]
moving on?

devvesa [9:48 AM]
it late! :simple_smile:

toni [9:48 AM] 
sure

devvesa [9:48 AM] 
set the channel topic: Deployment Tools Meeting - *Fuel Plugin*

devvesa [9:49 AM] 
That one is easy

devvesa [9:49 AM]
It' s under review by Mirantis

toni [9:49 AM] 
waiting for an answer

devvesa [9:49 AM] 
yes.

toni [9:49 AM] 
and today Carmela should start work on the Fuel MEM plugin

devvesa [9:49 AM] 
should we discuss about MEM here?

toni [9:49 AM] 
since presumably the puppet-midonet-mem will be able to be published

toni [9:50 AM]
@devvesa: it's an open source Fuel plugin :wink:

devvesa [9:50 AM] 
ooook

toni [9:50 AM] 
but no deep discussion necessary

toni [9:50 AM]
there's not much to say for now

devvesa [9:50 AM] 
No, just waiting from Mirantis. The guy who has to test it said the documentation seems good enough

devvesa [9:51 AM]
Which is good

toni [9:51 AM] 
:wink:

devvesa [9:51 AM] 
I still don't have received any feedback from the Test Plan that @aojea gave to them

devvesa [9:51 AM]
nothing else

toni [9:52 AM] 
ok

devvesa [9:52 AM] 
set the channel topic: Deployment Tools Meeting - *RDO Manager*

toni [9:52 AM] 
did you take a look at the roles?

devvesa [9:52 AM] 
We start a new topic!

toni [9:52 AM] 
and the abuse possibilities?

devvesa [9:52 AM] 
I'm afraid we will need to collaborate upstream

toni [9:52 AM] 
no doubt about that

toni [9:53 AM]
it's a good thing though :wink:

toni [9:53 AM]
opportunities for making friends :wink:

devvesa [9:53 AM] 
Today I'll send a mail to `rdo-list` and tripleO

devvesa [9:53 AM]
Yes. But the deadline can be affected

toni [9:53 AM] 
the deadline is fixed

toni [9:53 AM]
by the repo freeze

toni [9:54 AM]
so we either make it

toni [9:54 AM]
or we don't (edited)

toni [9:54 AM]
the deadline stays :stuck_out_tongue: (edited)

devvesa [9:54 AM] 
Did the chance to read my beautiful trello card? https://trello.com/c/S5dyAP17/5-rdo-manager-development-plan

toni [9:54 AM] 
no, I'll look at it after the meeting

devvesa [9:55 AM] 
It's about the work that (right now) I think we have to do

devvesa [9:55 AM]
I couldn't find any vendor-specific code on TripleO and related projects

toni [9:55 AM] 
yes

toni [9:55 AM]
we'd probably be the first

devvesa [9:56 AM] 
that can be good or bad :simple_smile:

toni [9:56 AM] 
so we get to be guinea pigs

toni [9:56 AM]
ok, just read it

toni [9:56 AM]
let's send the email

toni [9:56 AM]
and try the irc channel in parallel

devvesa [9:56 AM] 
I'm on the channel already

toni [9:57 AM] 
good

toni [9:57 AM]
do you know whom to ask? (edited)

devvesa [9:57 AM] 
on TripleO, no. on RDO, yes

devvesa [9:58 AM]
But I feel like most of the RDO folks are more involved than ever in TripleO

devvesa [9:58 AM]
well, better said: TripleO is mostly run by RDO folks

devvesa [9:59 AM]
We'll figure out

devvesa [9:59 AM]
Anything to add?

devvesa [10:00 AM]
ok

toni [10:00 AM] 
nope

devvesa [10:00 AM] 
set the channel topic: Deployment Tools Meeting - *All-in-one Kilo + 2015.06*

devvesa [10:00 AM] 
@tomoe: are you available?

toni [10:01 AM] 
he's on a meeting

toni [10:01 AM]
(so am I)

toni [10:01 AM]
:stuck_out_tongue:

devvesa [10:01 AM] 
I've added this topic since you asked for it a couple of times on the Open Floor

devvesa [10:01 AM]
oh

toni [10:01 AM] 
oh

toni [10:01 AM]
here he is

tomoe [10:01 AM] 
yeah i am

tomoe [10:01 AM]
in a meeting

toni [10:01 AM] 
I can even hear him typing

tomoe [10:01 AM] 
will catch you guys later

devvesa [10:01 AM] 
Ok. I update the situation and you can read it later

devvesa [10:02 AM]
Puppet OpenStack modules for Kilo were released about a month ago

devvesa [10:02 AM]
But the orchestration project: puppetlabs-openstack is not up to date

devvesa [10:02 AM]
I asked to puppetlabs people where to do and what was the release date for that

toni [10:02 AM] 
and from what we know there's not going to be

devvesa [10:02 AM] 
yup

toni [10:03 AM] 
so we could check if the RH ones also work for Ubuntu

toni [10:03 AM]
if it is the case

toni [10:03 AM]
use that

toni [10:03 AM]
otherwise

devvesa [10:03 AM] 
so I asked to them what they plan to use

toni [10:03 AM] 
we go the puppet way

devvesa [10:03 AM] 
is Ubuntu a requirement?

toni [10:03 AM] 
of defining every module separately (which I guess it's what the puppet people do)

toni [10:03 AM]
I guess it is not a hard one

devvesa [10:04 AM] 
I start to think that TripleO is the way to go

devvesa [10:04 AM]
They have an script called `instack.sh` that builds the undercloud

devvesa [10:04 AM]
in a single machine

devvesa [10:05 AM]
then you can use this undercloud to deploy midonet

toni [10:05 AM] 
yes, with all the puppet expertise RH has (foreman)

toni [10:05 AM]
there must be good reason they moved to that model

toni [10:06 AM]
however, that seems a bit cumbersome for our all-in-one needs

devvesa [10:06 AM] 
it depends

devvesa [10:06 AM]
if we keep a machine that's the undercloud

devvesa [10:06 AM]
we can deploy any all-in-one overcloud anywhere

devvesa [10:06 AM]
from that machine

toni [10:07 AM] 
yes

toni [10:07 AM]
I guess I still have to get used to a heavy deployer machine

toni [10:07 AM]
tbf, I want our future allinone to be based on Kolla (edited)

devvesa [10:08 AM] 
that would be good too, problem is always the same: lack of collaborators

devvesa [10:08 AM]
oh, I got the first Fuel review now :simple_smile:

toni [10:08 AM] 
the Kolla community would welcome us

devvesa [10:08 AM] 
https://bugs.launchpad.net/fuel-plugins/+bug/1485886
Fuel ISO# MirantisOpenStack-6.1 Description: Error running RPC method granular_deploy: Failed to execute hook 'midonet-fuel-plugin-2.0.0' Puppet run failed. Enviroment: OS: CentOS 6.5 Compute: QEMU Networking Setup: Neutron with GRE segmentation Ceph storage: No Additional services: all by default Steps to reproduce: 1. Install midonet plugin 2. Create new env 3. Enable midonet plugin 4. Deploy env with calico and following nodes: Controller Compute, cinder ...

toni [10:08 AM] 
it's more of a lack of time on our side

toni [10:09 AM]
`Deployment is failed` ?

toni [10:09 AM]
I love slavic English :simple_smile:

devvesa [10:10 AM] 
haha

devvesa [10:10 AM]
well, 10 minutes out of time. time to leave it?

devvesa [10:12 AM]
let's finish the meeting

devvesa [10:12 AM]
Thanks @toni!
```
### 2015-08-25
#### Meeting Agenda
Tuesday 25/8/2015 at at 1500 UTC (00:00 JST, 17:00 CEST, 8:00 PDT)

    Puppet Modules
    JuJu Ubuntu Reviews
    Fuel Plugin
    RDO Manager
    All-in-one Kilo + 2015.06
    Open Floor


#### Full logs
```
lucas [5:10 PM] 
set the channel topic: Deployment Tools Meetings

devvesa [5:10 PM] 
o/

lucas [5:11 PM] 
hi @devvesa

lucas [5:11 PM]
who else is here today?

carmela [5:11 PM] 
hi!

red [5:12 PM] 
o/

galo [5:13 PM] 
hi

vdo [5:13 PM] 
yo

lucas [5:13 PM] 
well I guess the agenda is the same as the last week so let’s start

lucas [5:13 PM] 
set the channel topic: Puppet Modules

devvesa [5:14 PM] 
Basically, the MidoNet is released and we fixed some bugs last week

devvesa [5:15 PM]
Now we have to see what will be the features of the next release

devvesa [5:15 PM]
besides MidoNet v2.0 compatibility

galo [5:16 PM] 
the main change is removal of midonet-api

galo [5:16 PM]
which I’m going to push upstream soon, hopefully, I’m trying to make mdts run with sandbox and no api but cluster

galo [5:16 PM]
ansible installs will need to update accordingly, they can do it from right now

galo [5:17 PM]
the change is simply to not install midonet-api at all, just midonet-cluster (which I think it alrady does)

devvesa [5:17 PM] 
well, the module should have compatibility for at least one version backwards, right?

galo [5:17 PM] 
no

galo [5:17 PM]
midonet-api goes away completely in v2

devvesa [5:17 PM] 
I mean the puppet one

galo [5:17 PM] 
ah of course yes

galo [5:17 PM]
I mean installers for v2

galo [5:18 PM]
they can be updated already so the sooner the better, because the moment I remove the midonet-api package they will break

galo [5:18 PM]
another change is that we’ll provide all tools in a single package

galo [5:18 PM]
midonet-tools or something, including mn-conf, mm-ctl, etc.

devvesa [5:18 PM] 
I'm afraid we'll not be able to start soon: there are still the JuJu reviews, the Fuel reviews, RDO deployment... and we are short of resources

galo [5:18 PM] 
that’s a problem then

galo [5:19 PM]
I don’t htink it’s bigger than a couple of hours tb

galo [5:19 PM]
tbh

galo [5:19 PM]
it is though a major blocker for release (and dev)

galo [5:19 PM]
afaik midonet-cluster is already being installed and used, so it’s a matter of not needing midonet-api

devvesa [5:20 PM] 
what's a blocker? the puppet module?

galo [5:20 PM] 
ansible mainly

galo [5:20 PM]
because if ansible breaks, all the dev pipeline breaks

devvesa [5:20 PM] 
we still have no one that works in ansible, right @vdo?

vdo [5:20 PM] 
with v2?

devvesa [5:20 PM] 
yup

galo [5:20 PM] 
ansible works with v2 already

vdo [5:20 PM] 
mostly yes, only BGP part is missing

devvesa [5:21 PM] 
oh, then much better to use ansible. Waiting for puppet modules is not realistic

devvesa [5:21 PM]
unless some other people joins the effort

vdo [5:21 PM] 
works with allinone

vdo [5:22 PM]
multinode is a WIP

devvesa [5:22 PM] 
today I've received a mail to start watching changes on Fuel 7... the amount of projects/installers we have to support is crazy

devvesa [5:23 PM]
also, for next Puppet module it would be good to have `mn-conf` compatibility

devvesa [5:23 PM]
so you can decide the configuration from the deployment tool (edited)

devvesa [5:24 PM]
anything to add @carmela , @toni?

carmela [5:24 PM] 
nope

toni [5:24 PM] 
I'm here

toni [5:24 PM]
sorry for the delay :stuck_out_tongue:

lucas [5:24 PM] 
np!

toni [5:25 PM] 
@galo ansible is internal at this point

toni [5:25 PM]
we will work on upstream ansible in due time :wink:

toni [5:25 PM]
@devvesa: we have an image to start checking fuel7

toni [5:26 PM]
and yes, we need to start adding mn-conf support

galo [5:26 PM] 
@toni internal or not, it’s a key part to develop

galo [5:26 PM]
wthout it the september release is at risk

toni [5:26 PM] 
but not to discuss in this forum

toni [5:27 PM]
unless we have it public

galo [5:27 PM] 
ok

toni [5:27 PM] 
which we should have also (public jenkins job)

toni [5:27 PM]
:wink:

devvesa [5:27 PM] 
even though, it is not a matter of willingness, it is a matter of time/resources

toni [5:28 PM] 
indeed

toni [5:28 PM]
:wink:

lucas [5:28 PM] 
ok, let’s move to the next topic

lucas [5:29 PM] 
set the channel topic: JuJu Ubuntu Reviews

toni [5:29 PM] 
we are stuck on testing

lucas [5:29 PM] 
indeed

toni [5:29 PM] 
but @lucas is setting up an awesome virtual deployment that should unstick the situation

lucas [5:30 PM] 
I’m facing a weird juju bootstrap error regarding metadata which is quite disapointing

lucas [5:30 PM]
I hope to find the solution today

lucas [5:31 PM]
in order to continue with the testing asap

toni [5:31 PM] 
if you can't get it working by the end of the day

toni [5:31 PM]
send me an email

toni [5:31 PM]
and I'll take a look

lucas [5:32 PM] 
ok, otherwise @toni what’s the status of the charms?

toni [5:32 PM] 
the status is that they deploy and stablish the relations

toni [5:32 PM]
it remains to test the cloud it deploys

toni [5:32 PM]
see if all the config is right

lucas [5:33 PM] 
then if all goes well we’ll wait for the reviews?

lucas [5:35 PM]
@toni

lucas [5:35 PM]
ok, next one

lucas [5:36 PM] 
set the channel topic: Fuel Plugin

toni [5:36 PM] 
well, I expect a couple of changes

toni [5:36 PM]
but yes

toni [5:36 PM]
For fuel

toni [5:37 PM]
the MidoNet plugin for 6.1

toni [5:37 PM]
we are already waiting for review from our Mirantis peers

toni [5:37 PM]
for the enterprise plugin, we are waiting for @carmela to publish puppet-midonet-mem in order to kick start the work and submission

carmela [5:38 PM] 
(regarding this, I’m currently doing the latest tests)

lucas [5:40 PM] 
I’ll also update the midonet fuel plugin test report with the tests I am running on a 6 node deployment: 3 controller+NSDB, 2 Compute and 1 GW

lucas [5:41 PM]
they will start testing the plugin tomorrow

lucas [5:41 PM]
any question?

lucas [5:42 PM]
next topic

lucas [5:42 PM] 
set the channel topic: RDO Manager

devvesa [5:43 PM] 
Status is: we haven't started yet

devvesa [5:43 PM]
last week I filled the blueprint , and today there is the TripleO meeting on IRC

devvesa [5:43 PM]
and we'll try to discuss it on the Open Discussion time

devvesa [5:43 PM]
@toni: @carmela ^^ (remember)

devvesa [5:44 PM]
I should deploy an RDO manager on some machine

devvesa [5:44 PM]
but I am busy right now with the packaging stuff

red [5:45 PM] 
python packages start to look very good :simple_smile:

devvesa [5:45 PM] 
rpm ones :stuck_out_tongue:

devvesa [5:45 PM]
There is a Linux distribution called Ubuntu, @red

devvesa [5:45 PM]
btw, I am merging your PR now

red [5:45 PM] 
How does Ubuntu matter for RDO?

devvesa [5:46 PM] 
Packaging work is for RDO and Ubuntu

devvesa [5:46 PM]
RDO manager is another job

devvesa [5:46 PM]
so I am buildind the python packages for both distros

devvesa [5:46 PM]
but that's not current discussion...

devvesa [5:47 PM]
nothing else

lucas [5:48 PM] 
thanks @devvesa

lucas [5:48 PM] 
set the channel topic: All-in-one Kilo + 2015.06

devvesa [5:48 PM] 
Here, we should consider what to do

devvesa [5:49 PM]
My best bet now is to fork `puppetlabs-openstack` from puppetlabs (which they said us that they won't maintain it)

devvesa [5:49 PM]
throw away `midonet-openstack`

devvesa [5:49 PM]
and work directly with our own fork

devvesa [5:50 PM]
we can not sell it as 'official project', but internal one

devvesa [5:51 PM]
for continuos deployment

devvesa [5:51 PM]
what do you think @carmela?

toni [5:51 PM] 
@devvesa: RDO manager takes precedence over ubuntu packaging

devvesa [5:51 PM] 
ubuntu packaging is almost done

toni [5:51 PM] 
well, tomorrow we should already work on RDO

toni [5:52 PM]
with whatever info we get tonight

devvesa [5:52 PM] 
oook

toni [5:52 PM] 
regarding puppetlabs-openstack

toni [5:52 PM]
yes, it will only be an internal thing

toni [5:52 PM]
our fork or subsitution if we develop one

toni [5:53 PM]
we are not in the business of maintaining such module

carmela [5:53 PM] 
I agree on forking puppetlabs-openstack, start to maintain it and getting rid of midonet-openstack

carmela [5:54 PM]
I don’t think our situation will change a lot with this, only that we’ll get rid of a middle step (currently midonet-openstack)

carmela [5:56 PM]
@toni eventually we’ll end up maintaining that module I guess, since they will stop to do it

toni [5:56 PM] 
@carmela: only internally

toni [5:57 PM]
we do not have the resources to cover it all

carmela [5:57 PM] 
I agree

lucas [5:58 PM] 
ok, we are almost done, time for

lucas [5:58 PM] 
set the channel topic: Open Floor

lucas [5:59 PM] 
nothing to  discuss? @devvesa do you want to comment something else regarding fuel?

devvesa [6:01 PM] 
yes

devvesa [6:01 PM]
next week I am on PTO

devvesa [6:02 PM]
:dancer:

devvesa [6:02 PM]
who will take over the meeting ?

toni [6:02 PM] 
I will

toni [6:02 PM]
thanks all

lucas [6:02 PM] 
we’re done for today

lucas [6:03 PM]
thank you for attending, see you next week 7:00 UTC

devvesa [6:03 PM] 
thanks @lucas, thanks @toni

carmela [6:03 PM] 
thanks all

red [6:04 PM] 
thanks everyone
```