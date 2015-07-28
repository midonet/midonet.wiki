## Agenda for the Meeting

Tuesday (28/7/2015) at 1500 UTC (00:00 JST, 17:00 CEST, 8:00 PDT)

* Puppet Modules
* Juju Ubuntu Reviews
* Fuel Plugin
* Open Floor

## Logs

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