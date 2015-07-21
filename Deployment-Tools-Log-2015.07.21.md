## Agenda for the Meeting

Tuesday (7/21/2015) at 0700 UTC (16:00 JST, 9:00 CEST, 0:00 PDT)

* Status of Puppet Modules
* Status of JuJu Ubuntu Reviews
* Status of Fuel
* Open Discussion

## Logs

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
