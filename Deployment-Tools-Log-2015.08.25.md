Meeting Agenda
--------------

Tuesday 25/8/2015 at at 1500 UTC (00:00 JST, 17:00 CEST, 8:00 PDT)

    Puppet Modules
    JuJu Ubuntu Reviews
    Fuel Plugin
    RDO Manager
    All-in-one Kilo + 2015.06
    Open Floor


Full logs
---------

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