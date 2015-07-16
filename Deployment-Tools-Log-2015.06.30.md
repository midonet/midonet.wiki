## Agenda for the Meeting

Tuesday (6/30/2015) at 1500 UTC (00:00 JST, 17:00 CEST, 8:00 PDT)

* Status of Puppet Modules
* Status of JuJu Ubuntu Reviews
* Status of Fuel
* Open bugs
* Open Discussion

## Logs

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
