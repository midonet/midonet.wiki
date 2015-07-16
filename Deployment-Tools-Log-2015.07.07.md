## Agenda for the Meeting

Tuesday (7/7/2015) at 0700 UTC (16:00 JST, 9:00 CEST, 0:00 PDT)

* Puppet Modules
* JuJu Ubuntu Reviews
* Fuel Plugin
* Ansible
* Open Discussion

## Logs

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