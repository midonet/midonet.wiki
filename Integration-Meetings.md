**Heads-up: This meeting series has been cancelled.**

_The information below is for archive purposes only. See [[Meetings]] for currently scheduled meetings._

***

* When: Tuesdays, alternating between 0700 and 0300 UTC, duration 30 minutes
* Where: [[#meetings on Slack|Communication#mailing-lists-and-slack-chat]]
* Who: Everyone interested in MidoNet integration with other systems such as OpenStack and Docker.

## Agenda for the Next Meeting

* ML2/Liberty
* Extraroute
* Tap-as-a-Service
* Distributed metadata service
* FWaaS

## Previous Meetings' Logs
* [[2015.10.20|Integration Meetings#2015-10-20]]
* [[2015.10.06|Integration Meetings#2015-10-06]]
* [[2015.09.08|Integration Meetings#2015-09-08]]
* [[2015.08.25|Integration Meetings#2015-08-25]]
* [[2015.08.11|Integration Meetings#2015-08-11]]
* [[2015.07.28|Integration Meetings#2015-07-28]]
* [[2015.07.14|Integration Meetings#2015-07-14]]
* [[2015.06.30|Integration Meetings#2015-06-30]]
* [[2015.06.16|Integration Meetings#2015-06-16]]

### 2015-06-16
```
ryu [4:03 PM] 
Hello everyone!

ryu [4:03 PM]
The first midonet integration meeting is starting

jf [4:04 PM] 
hi everyone!

galo [4:04 PM] 
hi

ryu [4:04 PM] 
I can already sense the excitement in this channel!  So who's here?

irenab [4:04 PM] 
hi

jf [4:04 PM] 
:simple_smile:

ryu [4:04 PM] 
Here's the agenda for today:  http://wiki.midonet.org/Integration%20Meetings

ryu [4:05 PM]
but feel free to add more topics as you wish

red [4:05 PM] 
hi

ryu [4:05 PM] 
I will add the log of this meeting to the meeting page later

ryu [4:06 PM]
let's get started

ryu [4:07 PM]
The first topic I want to discuss is the split of the Kilo plugin for legacy ZK-based MidoNet and the new Zoom-based midonet.

ryu [4:07 PM]
I've submitted a patch for it:  https://review.openstack.org/#/c/191918/

ryu [4:08 PM]
the motivation behind this was that prior to this patch, we had one plugin that needed to be compatible with several versions of MidoNet, and as we all know since MidoNet is going through huge makeover, it was becoming increasingly difficult to maintain the plugin

ryu [4:09 PM]
after some discussion over the mailing list and the developer channel, , we decided to split the plugin into two, but keep the branching/packaging unaffected

ryu [4:10 PM]
This has no impact on the deployment of the kilo plugin against the legacy ZK based MidoNet

ryu [4:11 PM]
but when upgrading to ZOOM-based midonet, it is expected that neutron.conf is also updated to point to the new plguin

ryu [4:11 PM]
so documentation needs to be updated for MidoNet v2 deployment

ryu [4:12 PM]
any question about this?  We tried to minimize the impact it would have on users

jf [4:12 PM] 
it looks good to me

ryu [4:13 PM] 
Ok great, let's keep going then.

ryu [4:13 PM] 
set the channel topic: Port security extension

ryu [4:14 PM] 
There is one feature that has NOT been merged yet, which is port security

ryu [4:14 PM]
allowed address pair, which is a different extension that was being worked on in parallel is merged

ryu [4:14 PM]
here is the patch:  https://review.openstack.org/#/c/187908/

ryu [4:15 PM]
it is not merged because while we were testing this, we came across the issues that led to splitting the plugins

ryu [4:16 PM]
also it had difficulty getting past the gate

ryu [4:16 PM]
but it's basically ready to be merged so i will do so

ryu [4:17 PM]
this effectively finishes the port security/allowed address group feature implementation since the midonet code for these features are already merged

ryu [4:17 PM]
@joe: is the best person to ask more about this particular feature, but let me know if you have questions about it

jf [4:18 PM] 
great news @joe @ryu

ryu [4:20 PM] 
not in agenda but the next topic is our plugin as sub-project of openstack

ryu [4:20 PM] 
set the channel topic: network-midonet as openstack sub-project

red [4:21 PM] 
:heart:

ryu [4:21 PM] 
@yamamoto: sent a patch to officially make `network-midonet` an openstack sub-project, and it has been accepted and as of last Saturday, this move has been completed

yamamoto [4:21 PM] 
joined #meetings by invitation from @ryu

ryu [4:21 PM] 
great job @yamamoto !!

red [4:21 PM] 
+1

adjohn [4:21 PM] 
Nice!

jf [4:22 PM] 
congratulations!

ryu [4:22 PM] 
there are some minor changes that must follow after this,such as updating .gitreview, .git/config, etc and these patches are already submitted (just struggling to get them past the flaky CI)

ryu [4:22 PM]
but for all you devs, make sure you update `.gitreview` and `.git/config` and replace `stackforge` to `openstack`

ryu [4:22 PM]
until these get merged

irenab [4:23 PM] 
does it affect devstack deployment?

ryu [4:23 PM] 
a patch has been submitted to change the default github URL to the correct one

ryu [4:24 PM]
https://review.openstack.org/#/c/190445/

yamamoto [4:24 PM] 
there seems to be some redirection set up so the old url might work without tweaks for a while

ryu [4:24 PM] 
@yamamoto: thanks good to know

ryu [4:25 PM]
ok on to the next topic, and I want to squeeze in a quick announcement now that @yamamoto is here

ryu [4:25 PM] 
set the channel topic: @yamamoto as core reviewer

ryu [4:26 PM] 
another awesome news is that @yamamoto has been accepted as the core reviewer of Neutron's Control team

ryu [4:26 PM]
congratulations @yamamoto !

irenab [4:26 PM] 
@yamamoto: congratulations!

ryu [4:26 PM] 
everyone in the community has given big +1s and quite appreciative of his past contributions and reviews

ryu [4:27 PM]
great job once again!

jf [4:27 PM] 
bravo :clap:

red [4:27 PM] 
great @yamamoto

yamamoto [4:28 PM] 
thank you

ryu [4:29 PM] 
ok now onto a topic that is less pleasing

ryu [4:29 PM] 
set the channel topic: CI/tempest

galo [4:29 PM] 
:smile:

ryu [4:30 PM] 
lately, we have not been able to merge our patches in mainly because the tempest tests are failing at the gate.  These are all scenario tests and looking at the log, they seem like race issues

ryu [4:30 PM]
i have seen this before but now I am seeing it consistantly

ryu [4:30 PM]
so i will take some time to look into this

galo [4:31 PM] 
@micucci: is coordinating to get thse passing

galo [4:31 PM]
on master,, old stack

ryu [4:31 PM] 
the failure occurs when a network deletion fails because there is still a port on the network i still in use (did not get deleted)

galo [4:31 PM] 
@tfukushima was also on it

irenab [4:31 PM] 
is it  for both plugins?

ryu [4:31 PM] 
@galo: cool thanks, @micucci let's sync up on our work

ryu [4:31 PM]
@tfukushima: you too

tfukushima [4:31 PM] 
joined #meetings by invitation from @ryu

galo [4:31 PM] 
so as far as a I know the status us:

micucci [4:32 PM] 
@ryu I'll come talk to you

galo [4:32 PM] 
tempset - master old stack is blocked because of a likely bug in mn-ctl

ryu [4:32 PM] 
@irenab: there is only one plugin right now

jf [4:32 PM] 
note that the release of MidoNet 2015.06 is pending tempest tests to succeed

galo [4:32 PM] 
it fails to bind ports, and the agent obviously doesn't pick them up

ryu [4:32 PM] 
@galo: is there a JIRA issue for that?  I can take a look

galo [4:32 PM] 
not sure about status, @tfukushima or @micucci should know

galo [4:33 PM]
sure let me find it

micucci [4:33 PM] 
MN-3616 on internal jira

ryu [4:33 PM] 
mm-ctl actually still uses an old config `use_neutron` to figure out whether to bind using zoom or not it seems

galo [4:33 PM] 
https://midobugs.atlassian.net/browse/MN-3616

micucci [4:33 PM] 
Maybe we should put it in external JIRA also, since it affects OSS?

galo [4:33 PM] 
it's there

micucci [4:33 PM] 
kk

ryu [4:33 PM] 
note that the tempest errors that I'm seeing at the plugin gate are something else

galo [4:33 PM] 
are those plugin-specific?

ryu [4:34 PM] 
it's happening on the old legacy ZK based API

micucci [4:34 PM] 
@ryu I'll swing by after meeting and take a look

ryu [4:34 PM] 
@irenab: that's probably what you were asking before

galo [4:34 PM] 
do we have an issue for it?

ryu [4:34 PM] 
no, i will create one

irenab [4:34 PM] 
@ryu, yes

ryu [4:34 PM] 
it might be something very specific to neutron

ryu [4:35 PM]
ok i'll create an issue and track that  one.

galo [4:35 PM] 
@micucci: you're right the issue is not in OSS, I'll move it there

micucci [4:36 PM] 
cool, thanks!

ryu [4:36 PM] 
also, just today, we are seeing regressions in midonet and the plugin patches are stalled as well

micucci [4:36 PM] 
sorry 'bout that :simple_smile:

ryu [4:36 PM] 
i don't want to solve this problem in this meeting, but we should consider setting up tempest at the gate of midonet

ryu [4:37 PM]
otherwise the plugin dev is severely affected and nothing can be merged

ryu [4:37 PM]
anyone has anything to add about the CI/gate topic?

galo [4:37 PM] 
https://midonet.atlassian.net/browse/MNA-514

ryu [4:37 PM] 
@galo: thanks

micucci [4:37 PM] 
@galo Thanks!

micucci [4:38 PM]
Only thing about tempest at gate is that it kind of takes a while to pull the whole all-in-one...

ryu [4:38 PM] 
right, there's definitely big trade-off

ryu [4:38 PM]
currently, plugin dev is stalled until all the midonet patches go in

micucci [4:39 PM] 
If parallelized, maybe it would actually take less time than MDTS, plus you'd probably only have to run the network_basic_ops scenario

micucci [4:39 PM]
so, maybe it's do-able.  Definitely the dev teams' call though

galo [4:39 PM] 
so far we plan to put it as gate only for the plugin right @ryu ?

ryu [4:39 PM] 
yes, that's how it is

galo [4:39 PM] 
I'll add one also as a post-merge for the rest of the components since we're heavily touching deps, but not as a real gate

ryu [4:39 PM] 
and i'm questioning this because there is no way to 'override' -1 in the openstack infra as far as i know

galo [4:39 PM] 
I see

micucci [4:40 PM] 
On my JClouds VM, ansible + tempest scenario test would take about 30 minutes would be my guess (edited)

ryu [4:40 PM] 
so we are rushing to help out on the midonet side

galo [4:40 PM] 
@ryu: sounds ok to decouple the processes IMO

ryu [4:40 PM] 
maybe post-merge is fine

galo [4:40 PM] 
that said, should we run a job on our infra ?

ryu [4:40 PM] 
and we can always revert

galo [4:40 PM] 
yeah, so recap:

galo [4:41 PM]
for plugin: don't run gate on OSt infra, but run as post-merge (strictly, per commit) on our infra

galo [4:41 PM]
for midonet: don't run gate; just run a regular (1-2-3 times a day) job in our infra

galo [4:41 PM]
makes sense

galo [4:41 PM]
?

ryu [4:42 PM] 
yes but not totally convinced.  Let's discuss this separately.

ryu [4:42 PM]
only 20 min left so i'm going to the next topic

ryu [4:42 PM]
we can revisit this if we have time later

micucci [4:42 PM] 
I think for MN, a few times a day should be okay unless there really are tons of integ/compat issues springing up...

ryu [4:43 PM] 
set the channel topic: ML2

ryu [4:43 PM] 
One of the major upcoming tasks we have for kilo is to make our current monolithic plugin into an ML2 mechanism driver

ryu [4:44 PM]
this has been something we have been wanting to look into, and we are hearing more demands for it lately

irenab [4:44 PM] 
@ryu: should we  do it for master and then backport?

ryu [4:44 PM] 
use case has been that they have an ML2 deployment already and wishes to also have midonet driver enabled in the same deployment

ryu [4:45 PM]
@irenab: I think that is a good idea

irenab [4:45 PM] 
@ryu: worth to mention midonet and other MDs are expected to manage completely separated network segments

ryu [4:45 PM] 
we have not cut the `stable/kilo` branch yet

ryu [4:45 PM]
so it is still master

ryu [4:46 PM]
we are just waiting for a few patches to be merged

ryu [4:46 PM]
and cut the branch

ryu [4:46 PM]
right, so far the expectations are that MN and other SDN drivers do not have to communicate

yamamoto [4:47 PM] 
do you have any plan about l3?

ryu [4:47 PM] 
@yamamoto: At this point, there seems to be no other choice but to go with L3 Service

ryu [4:48 PM]
and it does seem to have a 'provider' model

ryu [4:48 PM]
where i'm hoping that routers can be separated by midonet and others

irenab [4:48 PM] 
and probably use service type framework to have different L3 providers

irenab [4:48 PM]
for different segments

irenab [4:48 PM]
like in SR-IOV + Midonet case

ryu [4:49 PM] 
but definitely, that is where the most unknowns exist for me, so we need to get our hands dirty soon to experiment

irenab [4:50 PM] 
hopefully its more admin challenge to setup the deployment and less implementation challenge

ryu [4:51 PM] 
right, let's go deeper into ML2 elsewhere.  But it is the next big project for the neutron integration work

ryu [4:51 PM] 
set the channel topic: distributed metadata

ryu [4:51 PM] 
not in agenda but we should just share status

ryu [4:52 PM]
@yamamoto: and i briefly discussed this in the developer channel and were exploring the design in which we re-use the metadata agent of neutron instead of providing the proxy service ourselves

ryu [4:52 PM]
we are still in the prototype phase

ryu [4:52 PM]
the first logical step, i think, is to get rid of having to install DHCP agent/metadata agent on separate nodes

ryu [4:53 PM]
conceptually, we want everything to be fully distributed

ryu [4:53 PM]
we can always enhance the design on exactly what handles the proxy requests later

irenab [4:54 PM] 
@ryu: the idea you have can be potentially shared with other neutron implementations?

ryu [4:54 PM] 
@irenab:

ryu [4:54 PM]
which implementations you have in mind?

irenab [4:55 PM] 
for reusing dhcp/metada agents

irenab [4:55 PM]
or it is just being able to make similar integration as already in neutron?

irenab [4:56 PM]
would be great to see details of your idea

ryu [4:56 PM] 
yeah i know :simple_smile:  it's just an idea at this point

ryu [4:56 PM]
will definitely share

ryu [4:57 PM] 
set the channel topic: Mangnum/Container integration

ryu [4:57 PM] 
topic of container integration will be covered by @toni next week

ryu [4:57 PM]
he will lead the next integration meeting covering this very topic

ryu [4:58 PM]
I think we are running out of time

ryu [4:58 PM]
is there any topic that anyone wants to discuss in less than a minute?

ryu [4:58 PM]
:smile:

ryu [4:59 PM]
ok i'll end the meeting now

ryu [4:59 PM]
thanks everyone for attending!

ryu [4:59 PM]
@toni: or I will send a reminder for the next one

ryu [5:00 PM]
have a good day/evening!!
```
### 2015-06-30
```
yamamoto [4:03 PM]  hi

ryu [4:03 PM]  yes

ryu [4:03 PM] hello all

galo [4:04 PM]  hello

ryu [4:05 PM]  let's get started

ryu [4:05 PM]  set the channel topic: kilo support

ryu [4:06 PM]  Just an update on the Kilo plugin:  the plugin itself seems ok but the integration needs a bit more work as we found several bugs while manually testing

ryu [4:07 PM] I have created JIRA issues to track them:  MNA-588, MNA-587, MNA-589, MNP-162, MNA-590, MNA-586, MNA-585

ryu [4:07 PM] yes there are many but one fix is already on its way

galo [4:07 PM]  can those be covered with regression tests?

ryu [4:07 PM]  and another as well

ryu [4:07 PM] @galo: yes we need to expand the current tempest tests to cover these

galo [4:08 PM]  nice

ryu [4:08 PM]  i think one thing it proved is that the tempest coverage is fairly weak

ryu [4:08 PM] but at least for those that we found, we will create additional tests to avoid regression

galo [4:09 PM]  yep, I think that's a good approach

ryu [4:09 PM]  so kilo is on its way but after all the tests pass.  Next topic

ryu [4:09 PM]  set the channel topic: ML2

ryu [4:10 PM]  Converting our plugin to ML2.  Nothing new to update though it is almost certain that this will get started later this week or next week

ryu [4:11 PM] this will be for both liberty and kilo, and we have to figure out how we will handle ML2 version of Kilo to coexist with the monolithic version

ryu [4:11 PM] but let's focus on liberty first

ryu [4:11 PM] for that one

ryu [4:12 PM]  set the channel topic: Tap-as-a-Service

ryu [4:13 PM]  TaaS work has started but so far only on the midonet side

ryu [4:13 PM] @tfukushima: is taking on this task in the agent side

ryu [4:14 PM] I'm hoping that we get started in the integration side next week, but we shall see

ryu [4:15 PM] @tfukushima: are you around?

yamamoto [4:16 PM]  "agent side" means what agent?

ryu [4:16 PM]  could you give a quick update?

ryu [4:16 PM] midolman agent

ryu [4:16 PM] we are defining a new rule type called 'mirror'

yamamoto [4:16 PM]  then what's "midonet side"?

ryu [4:16 PM]  anything midonet (including midolman)

ryu [4:17 PM] not neutron

yamamoto [4:17 PM]  i got it thank you

ryu [4:18 PM]  np, @tfukushima you can update us next week since i know you just got started

ryu [4:18 PM]  set the channel topic: port security

ryu [4:19 PM]  port security is not yet merged but @joe is going to re-submit whenever he frees up.  he just needs to rebase

tfukushima [4:19 PM]  Hi, I started working on adding a new "Mirror" rule to protobuf, the cluster, Midolman model and the REST API model.

ryu [4:19 PM]  set the channel topic: distributed metadata

ryu [4:20 PM]  @tfukushima: cool thanks for the update

ryu [4:20 PM] @yamamoto: i know that you've made some progress on finalizing the design

ryu [4:20 PM] could you share the current status?

yamamoto [4:21 PM]  there are multiple altenatives suggested

yamamoto [4:21 PM] we need to decide which way to go

ryu [4:21 PM]  https://review.gerrithub.io/#/c/215904/  for those that are not familiar, this is where the discussion is taking place

yamamoto [4:22 PM]  implementation-wise, i wrote a skeleton proxy.

ryu [4:22 PM]  nice!

ryu [4:23 PM] I think the ideas that are thrown out all seem to work functionally, but need to commit to one to go forward.  Let's do that after the meeting

yamamoto [4:23 PM]  sure

ryu [4:24 PM]  set the channel topic: keystone v3 support

ryu [4:24 PM]  lastly, one thing that came up recently that we should really get started on, is the integration with keystone v3

ryu [4:25 PM] this involves mostly handling the new data models of v3

ryu [4:25 PM] in midonet API

ryu [4:26 PM] ok that is all I have for this week.  Next week @toni will lead more discussion on the container integration.

ryu [4:26 PM] anything anyone would like to add?

galo [4:26 PM]  nope

ryu [4:27 PM]  great, thanks everyone!

ryu [4:27 PM]4:27 have a good day
```
### 2015-07-14
```
ryu [4:27 PM] 
oh boy, back to ML2 :smile:

toni [4:27 PM] 
sorry, about the distraction

toni [4:27 PM]
couldn't help myself

ryu [4:28 PM] 
@irenab: i can't answer that right now as we need to dig in a bit more, so let's discuss furhter in the mailing list

ryu [4:28 PM]
we're kicking off ML2 now so i think we'll have a LOT more on this topic starting next week

irenab [4:29 PM] 
@ryu: not sure we need mailing list for this :simple_smile:

irenab [4:29 PM]
Will wait till next update

red [4:29 PM] 
Has it been decided yet whether we will do both monolithic AND ML2 in the future, or just ML2?

ryu [4:29 PM] 
but so far, nothing concrete, but it is the highest priority for the integration work

ryu [4:30 PM]
it will be both for liberty since we have not made any announcement to deprecate monolithic

ryu [4:30 PM]
we'll announce in liberty

red [4:30 PM] 
got it, thanks

ryu [4:30 PM] 
and remove it in M

red [4:30 PM] 
I see

ryu [4:31 PM] 
set the channel topic: Distributed Metadata Service

ryu [4:31 PM] 
@yamamoto: could you update us on the metadata project?

yamamoto [4:31 PM] 
i started to put the proxy into midolman

yamamoto [4:32 PM]
next thing is to implement necessary zk query

yamamoto [4:32 PM]
that's all for now

ryu [4:33 PM] 
ok thanks, so ZK query will be basically fetching data from ZOOM

ryu [4:33 PM]
so @bberg, @tomohiko @galo should be able to help with that

tomohiko [4:34 PM] 
joined #meetings by invitation from @ryu

ryu [4:34 PM] 
set the channel topic: container

ryu [4:34 PM] 
@toni: do you have anything you want to update us on?

toni [4:35 PM] 
@ryu: so many things... One does not know where to begin with

toni [4:35 PM]
:simple_smile:

toni [4:35 PM]
Kuryr is being born

toni [4:35 PM]
and it will be a docker plugin

toni [4:35 PM]
that translates docker requests into neutron calls

toni [4:36 PM]
so the usage it will make of Neutron should be similar to Nova

irenab [4:36 PM] 
@toni: you may need to help in pronouncing it

toni [4:36 PM] 
:wink:

ryu [4:36 PM] 
Kuryr -> awesome, though i have no idea how to pronounce it or what it means

toni [4:37 PM] 
Koo ryyyyyr

toni [4:37 PM]
It means Courier

toni [4:37 PM]
it's just Czech for it

toni [4:37 PM]
Kurýr

toni [4:37 PM]
actually

ryu [4:37 PM] 
i see, so 'yyyy' is the key

irenab [4:37 PM] 
https://review.openstack.org/#/c/200375/

ryu [4:38 PM] 
great job!!

toni [4:38 PM] 
:wink:

toni [4:39 PM]
@irenab: do you know how long it can take to get the infra sorted out?

toni [4:39 PM] 
looking forward to have a git repo

toni [4:39 PM] 
@tfukushima: you'll be soon sending patches to it :stuck_out_tongue:

toni [4:39 PM]
but it will have to be Python

irenab [4:39 PM] 
@toni: I do not think it takes long. Need to check that all comments are addressed.

ryu [4:39 PM] 
@tfukushima: loves python

toni [4:40 PM] 
he prefers Go

toni [4:40 PM]
ok

adjohn [4:40 PM] 
I prefer ArnoldC - https://github.com/lhartikk/ArnoldC

GitHub
lhartikk/ArnoldC
ArnoldC - Arnold Schwarzenegger based programming language

irenab [4:40 PM] 
@toni: I will check with Gal

toni [4:40 PM] 
cool

irenab [4:40 PM] 
@adjohn:  :simple_smile:

toni [4:41 PM] 
it runs on the JVM too

toni [4:41 PM]
I wonder if it has a good interop with Java

toni [4:41 PM]
if it does, I want to write a Midolman extension in it (edited)

adjohn [4:41 PM] 
It's written in Scala

adjohn [4:42 PM]
Sorry to derail

toni [4:42 PM] 
:smile:

red [4:42 PM] 
hit us with more cool on-topic stuff you're working on, @toni! :wink:

toni [4:43 PM] 
well, there is Juju

toni [4:43 PM]
xD

toni [4:43 PM]
then there is Magnum

toni [4:43 PM]
whis is looking at finishing the blueprint by the end of next week

toni [4:43 PM]
I did look a bit at LXD

toni [4:43 PM]
integrating with it is a bit like integrating with libvirt

toni [4:44 PM]
lxc is in C and looks a bit like libvirt arch wise

toni [4:44 PM]
then lxd is the daemon making config for it, so that would need some small patch too (it's in Go)

ernest [4:44 PM] 
hi

toni [4:44 PM] 
and finally nova-lxd, in Python

toni [4:44 PM]
would also probably need a small patch

toni [4:45 PM]
all in all, not a difficult effort if they would be willing to add a new port type

toni [4:45 PM]
it's not a priority though

ryu [4:46 PM] 
@toni: thanks for the update!

irenab [4:47 PM] 
@ryu: shall I update regarding QoS ?

toni [4:47 PM] 
you're welcome

ryu [4:47 PM] 
@irenab: yes, definitely

ryu [4:47 PM] 
set the channel topic: QoS

irenab [4:47 PM] 
There was neutron sprint for QoS support hosted by RH 2 weeks ago

irenab [4:48 PM]
http://www.ajo.es/post/123458887419/neutron-quality-of-service-coding-sprint
Tumblr
Ajo's blog
http://www.ajo.es/post/123458887419/neutron-quality-of-service-coding-sprint

irenab [4:48 PM]
This work is currently developed in neutron branch

irenab [4:48 PM]
Once it gets to stable phase, the plan to merge it into Liberty

irenab [4:49 PM]
This will add QoS API and plugin with reference implementation on OVS and SRIOV (edited)

irenab [4:49 PM]
The whole framework is extremely pluggable, so it will be easy for us to leverage for MidoNet

irenab [4:50 PM]
We just need to add capabilities on the MidoNet side

irenab [4:50 PM]
End of update

ryu [4:51 PM] 
thanks @irenab great progress on QoS

irenab [4:52 PM] 
you're welcome

ryu [4:52 PM] 
great, if no one else has anything more to add, I'll end the meeting

ryu [4:52 PM]
anyone?

ryu [4:53 PM]
ok thanks everyone!

irenab [4:54 PM] 
thank you
```
### 2015-07-28
```
hello everyone

ryu [4:05 PM]
the agenda is the same as two weeks ago:  
Kilo/Port Security
ML2/Liberty
Tap-as-a-Service
Distributed metadata service

ryu [4:06 PM]
also we should discuss `Liberty development`

ryu [4:06 PM] 
set the channel topic: Kilo

ryu [4:07 PM] 
we have been experiencing issues at the gate after switching the `master` to `stable/kilo`

ryu [4:07 PM]
and had to submit several patches to address the issues

ryu [4:07 PM]
I will investigate  more this week

ryu [4:08 PM]
but because of it, the port security patch is still in the queue

ryu [4:10 PM]
in general, i think we need to focus on cleaning up the CI

ryu [4:10 PM] 
set the channel topic: Liberty

ryu [4:11 PM] 
Liberty development has not started but it should.

ryu [4:11 PM]
I need to look at the Liberty upstream situation to know how we should tackle it

ryu [4:12 PM]
@yamamoto: do you have certain concerns with regards to Liberty plugin development?

ryu [4:12 PM]
we need to update the versioning

yamamoto [4:12 PM] 
nothing specific.  ml2 alone is big enough.

yamamoto [4:13 PM]
ml2 folks are tackling taskflow.  maybe it's better to watch at least.

ryu [4:13 PM] 
great, speaking of ML2, @joe has developed a working version that includes L2, L3, and SG, so that's really good progress

ryu [4:14 PM]
@yamamoto: good to know, we want to explore taskflow as well thanks

yamamoto [4:15 PM] 
any plan to merge @joe's ml2 stuff?

ryu [4:15 PM] 
i believe @joe said he needs to clean it up first

ryu [4:16 PM] 
set the channel topic: Tap-as-a-Service

ryu [4:17 PM] 
@tfukushima: was working on the midonet side for this.  @tfukushima are you around?

ryu [4:18 PM]
from the last conversation we had, he was able to get a very simple case working

ryu [4:19 PM]
but now he is working on docker integration so the progress may slow down a bit

ryu [4:20 PM]
the neutron side is not done yet at all, except that i believe the folks working Tap as a service were going to push their code to Stackforge soon

ryu [4:20 PM]
we should be able to leverage that

ryu [4:21 PM]
well it looks like it's been pushed:  https://github.com/stackforge/tap-as-a-service

GitHub
stackforge/tap-as-a-service
tap-as-a-service - Tap-as-a-Service is a project to introduce the functionality of port mirroring in OpenStack Neutron provisioned networks.

ryu [4:22 PM] 
set the channel topic: distributed metadata service

ryu [4:22 PM] 
@yamamoto: i know that there have been more discussion on this design lately.  Could you give us status on this?

yamamoto [4:23 PM] 
spec is ready to review  https://review.gerrithub.io/#/c/215904/

yamamoto [4:23 PM]
and there's another proposal from duarte https://docs.google.com/document/d/1Nxp_LG19tEb1N7SjmVfiJ2I2PM-I6Q_5enqL6kQuxVs/edit#

yamamoto [4:24 PM]
and there's wip implementation https://review.gerrithub.io/#/c/239606/

yamamoto [4:24 PM]4:24
early reviews are welcome

yamamoto [4:24 PM]
it passes tempest

ryu [4:25 PM] 
great progress, will review!

ryu [4:25 PM]
you added metadata tests to tempest?

yamamoto [4:26 PM] 
yes

yamamoto [4:26 PM]
it's under review

ryu [4:26 PM] 
awesome

yamamoto [4:26 PM] 
https://review.openstack.org/#/c/192059/

yamamoto [4:27 PM]
a note about the wip impl; i has my hostname hardcoded, so it won't run on your env. :simple_smile:

ryu [4:27 PM] 
got it

ryu [4:28 PM]
ok that's about all we have for today unless someone wants to raise a point

ryu [4:29 PM]
thanks, and have a good day all!

yamamoto [4:29 PM] 
thank you

```
### 2015-08-11
```
@here: hi everyone.  Sorry I am so late to the integration meeting

ryu [4:28 PM]
i completely forgot but if anyone's around, let's do it now

yantarou [4:29 PM] 
everyone forgot :wink:

ryu [4:33 PM] 
ok then let me just provide some updates as we have some good progress on various projects

ryu [4:35 PM]
first, ML2 for Liberty is close to completion.  There is a patch https://review.openstack.org/#/c/208785/ that implements the ML2 drivers, and @joe is going to submit another patch after that which should be the last one

ryu [4:35 PM]
by completion, i mean unit tests passing, we still need to set up the gate and do more testing

ryu [4:35 PM]
but unit tests are passing

ryu [4:36 PM]
there is also a patch for 'extra routes' extension in review:  https://review.gerrithub.io/#/c/242691/  which is very close to getting merged

ryu [4:37 PM]
distributed metadata patch is also in review https://review.gerrithub.io/#/c/239606/ and it is also getting close to completion.  Great job @yamamoto !

ryu [4:38 PM]
i've also gotten started on FWaaS, both translation and neutron plugin:  https://review.gerrithub.io/#/c/242758/  https://review.openstack.org/#/c/210844/

ryu [4:38 PM]
they are still WIP

ryu [4:39 PM]
tap-as-a-service has been pushed to stackorge:  https://github.com/stackforge/tap-as-a-service  so we can leverage this API to implement port mirroring

GitHub
stackforge/tap-as-a-service
tap-as-a-service - Tap-as-a-Service is a project to introduce the functionality of port mirroring in OpenStack Neutron provisioned networks.

ryu [4:39 PM]
this work has started also

ryu [4:40 PM]
the agent side is still implementing port mirroring, and the neutron side has not started

yantarou [4:45 PM] 
thanks for the update @ryu
```
### 2015-08-25
```
ryu [4:00 PM] 
set the channel topic: integration meeting

ryu [4:00 PM] 
@here: hi everyone, integration meeting starting now

ryu [4:00 PM]
who's around?  :simple_smile:

yamamoto [4:00 PM] 
hi

red [4:00 PM] 
o/

tomoe [4:00 PM] 
hi

ryu [4:01 PM] 
today, I want to try out a slightly different format.  I have moved the blueprints and bugs from JIRA to Launchapd for anything networking-midonet related

ryu [4:01 PM]
and want to go over them

ryu [4:01 PM]
since they incorporate the agenda listed in the wiki page

ryu [4:02 PM]
I believe everyone is mostly working on features, so let's go over the existing blueprints:  https://blueprints.launchpad.net/networking-midonet

ryu [4:03 PM]
Among these, I would like to go over the high and medium priority ones

ryu [4:04 PM]
plus we should get updates on the metadata work

ryu [4:04 PM]
anyway let's get started

ryu [4:04 PM] 
set the channel topic: devstack-cleanup

ryu [4:04 PM] 
I created this blueprint as a placeholder for all the devstack related cleanup work intended for Liberty

ryu [4:05 PM]
if you go to that blueprint, you will see a number of commits made as part of this work

ryu [4:06 PM]
I do have one clean-up patch submitted (https://review.openstack.org/#/c/203483/) that I need to update.  I updated `plugin.sh` to mimic the way `ovn` was done, so it's not a critical change.

ryu [4:06 PM]
I'm planning to close this blueprint once that is merged

ryu [4:07 PM]
if anyone wants to clean up devstack, feel free to refer to this blueprint if still open

ryu [4:07 PM] 
set the channel topic: midonet-devstackgaterc

ryu [4:08 PM] 
related, I have a patch still waiting for +2 in project-config (https://review.openstack.org/#/c/207731/)

ryu [4:09 PM]
this patch, once merged, will give us control over what tempest tests to run at the gate (and potentially other things we may want to customize in local.conf) directly from our `networking-midonet` project

yamamoto [4:10 PM] 
i expect it fixes ml2 job too

ryu [4:10 PM] 
@yamamoto: will this also fix the ml2 job?

ryu [4:10 PM]
what is currently broken in the ML2 job?

yamamoto [4:11 PM] 
ml2 job is currently broken due to $BASE usage

yamamoto [4:11 PM]
which is fixed by your patch

ryu [4:11 PM] 
oh i see, right, so this is rather critical

ryu [4:11 PM]
thanks for the reminder

ryu [4:11 PM]
i'll try pinging infra on IRC today

ryu [4:12 PM] 
set the channel topic: liberty-devstack-default-to-midonet-v2

ryu [4:13 PM] 
also related, soon, we will need to switch Liberty devstack to point to midonet v2 by default as v1 is getting phased out

ryu [4:13 PM]
in fact, I have started seeing some patches in MidoNet to remove the v1 code

ryu [4:13 PM]
I need to get the status on that

yamamoto [4:13 PM] 
v2 is ready already?

ryu [4:14 PM] 
no I would not call it ready.  It is passing all the tempest tests but still failing some 'midokura' tempest tests.  The remaining tests failing are from LBaaS and SG related

ryu [4:15 PM]
so I need to find out what the plans are

ryu [4:15 PM]
so not to leave it at a state where we don't have any working version

yamamoto [4:15 PM] 
what's 'midokura' tempest tests?

ryu [4:16 PM] 
there are additional tempest tests that are maintained by midokura that are not (or have not yet) pushed upstream

ryu [4:16 PM]
and for LBaaS, because our implementation has special constraints, these tests cannot be pushed upstream

ryu [4:17 PM]
though I have seen cases recently where the tempest tests are pushed down to the sub-projects

ryu [4:17 PM]
like LBaaS for example, i see tempest tests maintained within their project

ryu [4:17 PM]
I would like to see us doing the same

yamamoto [4:17 PM] 
sure

yamamoto [4:18 PM]
is midokura fork of tempest publically available?

ryu [4:18 PM] 
no it is not but I believe the only reason is that it just hasn't been made public yet, but I don't see any reason why it shouldn't be

ryu [4:18 PM]
@tomoe: maybe you have some insight on this?

yamamoto [4:19 PM] 
probably making it public would be the easiest first step.

ryu [4:19 PM] 
agreed

tomoe [4:19 PM] 
we have a plan to open it

ryu [4:19 PM] 
cool

tomoe [4:20 PM] 
i proposed last week, and haven’t had any objections. so it will happen

ryu [4:20 PM] 
@tomoe: great to hear

ryu [4:20 PM]
looking forward to hearing the announcement

ryu [4:21 PM]
I'll investigate more how we can migrate our tests to `networking-midonet`

ryu [4:21 PM] 
set the channel topic: midonet-fwaas

ryu [4:21 PM] 
I want to give a brief update on my FWaaS work

ryu [4:22 PM]
all the patches are in review, and the translation patch has gone through several reviews.

ryu [4:22 PM]
the only thing blocking is that everyone is busy, and FWaaS is a lower priority than stabilization (or completion) of v2

ryu [4:22 PM]
so that's understandable

ryu [4:23 PM] 
set the channel topic: midonet-tap-as-a-service

ryu [4:24 PM] 
the story is the same for tap as a service.  Port mirroring feature in the agent is in review.  Relatively speaking, people are more occupied with v2 issues and the features are not getting too much attention.  So not much to report here on these this week.

ryu [4:24 PM] 
set the channel topic: midonet metadata service

ryu [4:25 PM] 
one feature that should be getting a lot of attention is the metadata service one

ryu [4:25 PM]
@yamamoto: could you update on this one?

yamamoto [4:25 PM] 
sure

yamamoto [4:25 PM]
i recently moved it to reactive model

yamamoto [4:26 PM]
and removed proactive flow installation

yamamoto [4:26 PM]
it still has a design question

yamamoto [4:26 PM]
having a vport or not

yamamoto [4:26 PM]
for the port used for proxy

yamamoto [4:27 PM]
currently it has no vport

yamamoto [4:27 PM]
so i needed to introduce some additional machinary to output packet via the port

ryu [4:27 PM] 
i see.  how significant is the change required to add the vport to the design?

yamamoto [4:28 PM] 
i don't know.  i still don't see how the semantics of the vport should be.

ryu [4:28 PM] 
ok it's probably best to discuss the details offline then.  Thanks for the update.

ryu [4:29 PM] 
set the channel topic: Bugs

ryu [4:29 PM] 
https://bugs.launchpad.net/networking-midonet

ryu [4:30 PM]
I don't think we need to go through them all, and I just created this list by copying over those that existed in JIRA, so I need to spend more time cleaning them up

ryu [4:30 PM]
some of the 'high' priority ones may not be applicable.  I will clean them up before the next meeting so that we can triage properly.

ryu [4:30 PM]
I am wondering also if we should have a separate meeting for bug triage

ryu [4:31 PM]
I dont' want to bombard people with meetings, and we dont' have a big list of bugs

ryu [4:31 PM]
so I figured we can do them together in this meeting

ryu [4:31 PM]
if anyone objects, please let me know

yamamoto [4:31 PM] 
no objection from me

toni [4:32 PM] 
I agree with it

ryu [4:33 PM] 
@yamamoto: thanks.  Let me take a stab at this list and present a cleaner one.  Feel free to grab them and ask me questions about them if you have bandwidth to take them

ryu [4:33 PM]
looking at this list right now, I don't see anything that is truly 'High' priority

ryu [4:34 PM]
well actually let's go over the new ones quickly

ryu [4:34 PM]
they are created after the migration so they are valid

ryu [4:34 PM]
https://bugs.launchpad.net/networking-midonet/+bug/1475861
Error seen in the Red Hat dashboard after enabling keystone v3 in horizon: it appears that Horizon is making a call: get_version_from_service(service) and it's trying to parse the endpoints of the service, and at least for the midonet service the array of endpoints is empty and that throws an error: IndexError: list index out of range Extract from the request: ```Environment: Request Method: GET Request URL: http://1.2.3.4/dashboard/admin/info/ Django Version: 1.6.5 Python Version: 2.7.5...

ryu [4:35 PM]
this is actually not a plugin issue but the midonet API issue

ryu [4:35 PM]
though it was create by me :disappointed:

ryu [4:36 PM]
midoent API does not support keystone v3, but since it's not a networking midonet issue, i won't discuss it here

ryu [4:38 PM]
so this one:  https://bugs.launchpad.net/networking-midonet/+bug/1475862
This is not a blocker, but we should definitely look at it. The test setUpClass (tempest.api.network.admin.test_lbaas_agent_scheduler LBaaSAgentSchedulerTestJSON) FAIL fails because our plugin reports the following supported extensions: root@jenkins-centos7-kilo-controller ~(keystone_admin)$ neutron ext-list +-----------------------+---------------------------------+ | alias | name | +----------------------...

yamamoto [4:38 PM] 
does horizon know about midonet directly?

toni [4:38 PM] 
no

yamamoto [4:39 PM] 
then why the endpoint of midonet matters?

ryu [4:40 PM] 
horizon goes to neutron

ryu [4:41 PM]
i think it's still a good idea to regiester midonet API in keystone

ryu [4:42 PM]
we don't do that currently as the design was chosen for the midonet API to be the proxy

ryu [4:42 PM]
anyway i digress

ryu [4:42 PM]
back to the bug above, as the ticket says, we should remove `lbaas_agent_scheduler` extension since we don't use it

ryu [4:43 PM]
actually this was moved from JIRA so I need to see if this is still a problem

ryu [4:43 PM]
will update this ticket today after investigation

ryu [4:44 PM]
https://bugs.launchpad.net/networking-midonet/+bug/1477377  this was neglected (my fault) so I need to update
for the latest version of devmido, neutron importer is turned off by default.

ryu [4:44 PM]
devstack/devmido no longer enables neutron importer by default

ryu [4:45 PM]
it shouldn't be enabled by default

ryu [4:45 PM]
https://bugs.launchpad.net/networking-midonet/+bug/1480766  @yamamoto do you think we can close this?
this bug tracks changes to put networking-midonet docs on docs.openstack.org

yamamoto [4:46 PM] 
yes let's close it

ryu [4:46 PM] 
great thanks

ryu [4:47 PM]
https://bugs.launchpad.net/networking-midonet/+bug/1483959
In the ML2 mechanism driver for MidoNet, validate against the port types that midonet actually supports.

yamamoto [4:49 PM] 
is it about device_owner?

ryu [4:50 PM] 
i believe so... I'm trying to refresh my memory on this.  I remember this was from a comment made by @irenab

ryu [4:50 PM]
on the ML2 patch

yamamoto [4:51 PM] 
if it's about device_owner, nothing specific to ml2 variant, right?

ryu [4:51 PM] 
oh yes you're right

irenab [4:51 PM] 
I believe we should not handle ports for unsupported device owner, makes sense in ML2, since other MD may handle it

irenab [4:52 PM]
I think its different for monolithic plugin

irenab [4:52 PM]
if unsupported port type  created for plugin, it whould be exception, in ml2 it maybe just ignored

ryu [4:53 PM] 
exception from the midonet API?

ryu [4:53 PM]
yeah that would happen right now

irenab [4:53 PM] 
I think for ML2 in should not get into midonet

ryu [4:53 PM] 
still, might as well add it to both if such validation exists

ryu [4:53 PM]
probably won't hurt

irenab [4:54 PM] 
yes, just wanted to mention that handling of unsupported type is different for ML2 and plugin

ryu [4:54 PM] 
what is the consequence in ML2 though, without the validation?  It would give an impression that this port type was created successfully evne though it's not handled by MN?

ryu [4:55 PM]
but if MN MD throws an exception, wouldn't the request fail?

irenab [4:55 PM] 
if port is not handled by any of the MDs, it will be in binding_failure state

ryu [4:55 PM] 
i see, so that is not all that bad

ryu [4:56 PM]
@irenab: do you think this low/medium/high priority?

irenab [4:56 PM] 
As long as we plan to be the only MD to server 'normal' vnic_type, it is not more than Medium

ryu [4:57 PM] 
ok let's set it at medium then

irenab [4:57 PM] 
not sure what are criterias for L/M/H. Any policy on this?

ryu [4:58 PM] 
let's just follow what's stated in launchpad

ryu [4:58 PM]
Medium here means
```Fix when convenient, or schedule to fix later.
```

irenab [4:58 PM] 
+1

ryu [4:59 PM] 
ok done

ryu [4:59 PM]
https://bugs.launchpad.net/networking-midonet/+bug/1483961
In midonet ML2, SG callback methods should have unit tests.

ryu [4:59 PM]
this is also from @irenab 's comment.  SG callback missing unit tests

ryu [5:00 PM]
this one is hard to prioritize but I would say either 'low' or 'medium'.  Security Groups is tested by our unit tests I believe

ryu [5:01 PM]
so unless we want to test special cases in the callback, the tests won't buy us much, and the SG callback code is quite small

yamamoto [5:01 PM] 
unit tests?  you mean tempest?

ryu [5:02 PM] 
no i meant in our `MidonetPluginML2TestCase` class, we run `TestMidonetSecurityGroupML2` tests

ryu [5:02 PM]
doesn't that load all our callback class as well?

irenab [5:03 PM] 
if it does check with callbacks, I guess you can close the bug

yamamoto [5:04 PM] 
if "not crash" is good enough, sure.

irenab [5:06 PM] 
we always can add tests, when run into a bug :simple_smile:

ryu [5:08 PM] 
@yamamoto: right, i dont' think `TestMidonetSecurityGroupML2` is thorough but there is not much code in SG callback either (though I'm sure we can always come up with tests)

ryu [5:08 PM]
sounds like we are generally ok with closing.  Is that right?

irenab [5:08 PM] 
lets set it L or M, I beleive there are more important items for now

ryu [5:09 PM] 
ok i'll set it to L then

ryu [5:09 PM]
done

ryu [5:09 PM]
its' a low hanging fruit bug

ryu [5:09 PM]
not a bad thing to have it around

ryu [5:10 PM]
the last one is https://bugs.launchpad.net/networking-midonet/+bug/1486943
Currently, arbitrary string goes through the API and users would not notice an error if they have a typo.

ryu [5:10 PM]
@tomoe: reported this, and I saw this myself

ryu [5:11 PM]
when configuring the `uplink` network, we seem to be missing validation against unsupported network types

ryu [5:11 PM]
we seem to accept any

ryu [5:12 PM]
IMO this is a 'H' priority

ryu [5:12 PM]
at least no lower than 'M'

ryu [5:12 PM]
but I think we need to fix this for Liberty though it doens't necessarily break the functionality

ryu [5:12 PM]
also we don't allow update of the network type

ryu [5:12 PM]
so once you misconfigure it, you will have to start over

ryu [5:13 PM]
I am setting it to 'H' considering the effect on the user experience, targeting for Liberty RC1

ryu [5:14 PM]
unless anyone feels differently

yamamoto [5:14 PM] 
i tend to think it's a responsibility of backend

ryu [5:14 PM] 
so midonet API throwing error?

yamamoto [5:14 PM] 
no opinion about importance

yamamoto [5:15 PM]
yes

ryu [5:17 PM] 
i think if accepting the request leaves the backend in a bad state, I tend to think that way.  But I also tend to avoid leaving business logic validation in the plugin layer.  I cant' decide where this fits.  If a network type that is completely unknown to midonet is sent, it does make sense that we throw an error there.

irenab [5:18 PM] 
@ryu: I think plugin should verify if network type is supposed to be managed by backend

irenab [5:18 PM]
at least for ML2 case it would make sense, since there maybe someone else who can handle it

yamamoto [5:20 PM] 
just to be sure, we are talking about changing this, right?  https://github.com/openstack/networking-midonet/blob/master/midonet/neutron/db/provider_network_db.py#L64-L73

GitHub
openstack/networking-midonet
networking-midonet - Midonet Neutron Plugin

ryu [5:21 PM] 
hmm, i see my awesoem comment

ryu [5:22 PM]
it was due to horizon

ryu [5:22 PM]
ok

ryu [5:22 PM]
let's talk separately (on the bug ticket) about this

ryu [5:23 PM]
we are WAY past our time limit

ryu [5:23 PM]
thanks for the participation folks!

irenab [5:23 PM] 
thank you for running the meeting! Bye

ryu [5:24 PM] 
bye!

red [5:24 PM] 
thanks @ryu :simple_smile:

yamamoto [5:24 PM] 
bye


```
### 2015-09-08
```
ryu 6:59 AM set the channel topic: integration meeting
ryu 6:59 AM @here: hi all
tomoe 7:00 AM hello
aojeam 7:00 AM hi
ryu 7:01 AM let's get the meeting started.  Let's go over the current blueprint and bug status!
blueprints:  https://blueprints.launchpad.net/networking-midonet
let's focus on those that are targeted for Liberty
and see where we are with these
ryu 7:03 AM set the channel topic: devstack clean up for liberty
ryu 7:03 AM https://blueprints.launchpad.net/networking-midonet
https://blueprints.launchpad.net/networking-midonet/+spec/clean-up-devstack-plugin
Clean up devstack's plugin.sh file by decoupling it from the neutron_legacy script of devstack.
we have a blueprint dedicated to fix all the issues that we have with devstack and to prepare for the liberty release
currently we are having issues at the gate as there have recently been changes to Neutron that seemed to break our unit tests
there have been several contributing factors
including changes in neutron that seemed to have broken our unit tests
but there is also another which is the recent change in midonet itself, where the 'v1' architecture code has started getting removed from the master branch
more precisely, the 'midonet-api sub-project has been practically removed, becuase now REST API is served directly from the midonet-cluster sub-project
as a consequence of this, devstack had to be adjusted, so that neutron points to the correct API port, and to start the correct servcies
@yamamoto: has been working on stabilizing the gate and i have also submitted patches to adjust devstack to midonet v2 architecture
this work is still ongoing so i will keep this blueprint open until we get these patches merged
so if anyone is using devstack and seeing errors when running against the master branch of midonet, you may want to get these patches
fixing the gate is the highest priority right now
https://blueprints.launchpad.net/networking-midonet/+spec/midonet-devstackgaterc
To be able to configure devstack gate settings from network-midonet, add devstackgaterc file. This file will be sourced from the jenkins midonet project config file of the openstack infra project.
related, we now got the patch that allows us to configure the tests to run within the networking-midonet project
i will close this blueprint
any comments on the gate/devstack issues?
ryu 7:15 AM set the channel topic: fwaas
ryu 7:15 AM https://blueprints.launchpad.net/networking-midonet/+spec/midonet-fwaas
Implement FWaaS as a plugin in an agent-less way. Also include router insertion extension.
FWaaS support is planned to be included in Liberty.  This requires that midonet supports FWaaS as well.  The patches for the midonet side are still in review, but expected to go in for the 2015.09 release, which is at the end of this month.
there is no update on the plugin side but once the midonet side provides the support, we will try to get the patches in the plugin side in
ryu 7:20 AM set the channel topic: tap-as-a-service
ryu 7:20 AM https://blueprints.launchpad.net/networking-midonet/+spec/midonet-tap-as-a-service
Implement Tap-as-a-Service in MidoNet. https://launchpad.net/tap-as-a-service
the port mirroring feature is merged in midonet, both the agent and the API.  it's missing some tests but they will be submitted soon
no work is done in the neutron side, but i am still hopeful that we can get this in for Liberty
so as it stands now, midonet 2015.09 release will have the port mirroring capability, and the remaining work is to implement the tap-as-a-service driver to integrate with neutron
ryu 7:23 AM set the channel topic: distributed metadata service
ryu 7:24 AM @yamamoto: could you give us a quick update on the metadata service?  This is the last remaining feature that we intend to have it made available for midonet 2015.09
yamamoto 7:24 AM no major changes since the last meeting
patches are still waiting for review
networking-midonet patches are blocked by gate failure you mentioned
i hope midonet-side will be merged soon
ryu 7:26 AM ok thanks, since the midonet release is coming up soon, we should get those merged soon.  I'll also ping the reviewers
let's go over the high priority bugs:  https://bugs.launchpad.net/networking-midonet
ryu 7:27 AM set the channel topic: bug triage
ryu 7:29 AM this one, I believe i can close: https://bugs.launchpad.net/networking-midonet/+bug/1458871  (probably forgot to do so after the last meeting)
according to http://logs.openstack.org/06/184306/1/check/check-tempest-dsvm-networking-midonet/f2d8631/logs/localrc.txt.gz, it doesn't have Q_PLUGIN=midonet. it means the default plugin (ml2) is being used until it's overwritten by midonet's devstack/settings. currently it happens to work because has_neutron_plugin_security_group for ml2 and midonet are identical. note: has_neutron_plugin_security_group is used earlier than "source" phase. i think at least two things need to be fixed: - C...
yamamoto 7:29 AM yes it can be closed
ryu 7:30 AM ok done
https://bugs.launchpad.net/networking-midonet/+bug/1475860  this one, we have not been able to reproduce.
Not sure if related to MNP-176 but appeared just after this issue in the neutron logs. It's an ERROR in the logs so, if it's not a real problem from the functional side, it should be downgraded to WARNING. 2015-07-08 12:12:08.989 7170 ERROR neutron.api.v2.resource [req-deb483c4-86bb-43f5-8cf3-05be240093d6 None] create failed 2015-07-08 12:12:08.989 7170 TRACE neutron.api.v2.resource Traceback (most recent call last): 2015-07-08 12:12:08.989 7170 TRACE neutron.api.v2.resource File "/usr/lib...
it was originally filed in JIRA a while back, and since it has not been a problem, I am going to close this
i believe this bug was already fixed in Juno, but the bug was filed when a juno package that did not have hte fix wa used
we have been running juno for a while without seeing this
yamamoto 7:31 AM it it from a tempest run?
ryu 7:32 AM yes, it failed and then a fix was made
then some time later this test failed in a reported environment
but not since, and i believe that environment did not contain the aforementoined patch
well that is only my guess
@tomoe: do you know if we have ran juno tempest tests? (edited)
or plan to soon?
yamamoto 7:34 AM i think i've seen the error ('None' is not in ['IPv4', 'IPv6']) with non-midonet environment.  i thought it was normal.
ryu 7:35 AM oh as in this is an error from the negative test
ok good point, i will verify it
there was an issue with incompatible ethertype submitted (numerical vs string) before
which I was assuming was the cause but reading more carefully, i think you're right that it's a different issue (or non-issue)
https://bugs.launchpad.net/networking-midonet/+bug/1482080
In devstack settings file for stable/kilo, the midonet branch should be pointing to 'staging/v2015.06' instead of master for tempest tests since the master midonet code will soon become incompatible.
this can be included in part of the devstack clean-up
yamamoto 7:39 AM is it about v1 removal?
https://review.openstack.org/#/c/220887/
ryu 7:40 AM @yamamoto: it was meant to include that and also pinning the plugin to the released midonet.  Thanks for that patch.  Let's use the patch for this ticket
yamamoto 7:41 AM is staging is better than stable?
ryu 7:42 AM good question, it's hard to say.  Staging gets bug fix backports, and stable gets these only if new midonet is released (if at all)
stable is created from staging
i think stable is fine
let's keep it that way
it's what users use
https://bugs.launchpad.net/networking-midonet/+bug/1475861  I'm going to change this to a blueprint.  Keystone v3 support is a new feature not a bug.
Error seen in the Red Hat dashboard after enabling keystone v3 in horizon: it appears that Horizon is making a call: get_version_from_service(service) and it's trying to parse the endpoints of the service, and at least for the midonet service the array of endpoints is empty and that throws an error: IndexError: list index out of range Extract from the request: ```Environment: Request Method: GET Request URL: http://1.2.3.4/dashboard/admin/info/ Django Version: 1.6.5 Python Version: 2.7.5...
https://bugs.launchpad.net/networking-midonet/+bug/1475862
This is not a blocker, but we should definitely look at it. The test setUpClass (tempest.api.network.admin.test_lbaas_agent_scheduler LBaaSAgentSchedulerTestJSON) FAIL fails because our plugin reports the following supported extensions: root@jenkins-centos7-kilo-controller ~(keystone_admin)$ neutron ext-list +-----------------------+---------------------------------+ | alias | name | +----------------------...
i have not had chance to verify this, but will do so soon
but I believe this is already fixed as noted in the comment
we should already be skipping this test as tempest tests are passing
https://bugs.launchpad.net/networking-midonet/+bug/1477377 this is alos fixed, but I will update with more detailed description and close it
for the latest version of devmido, neutron importer is turned off by default.
https://bugs.launchpad.net/networking-midonet/+bug/1490852
this bug tracks the status of decomposition phase2 for midonet plugin
i'm going to set this to 'high' priority
thanks @yamamoto for the patch and looks like it's close to getting merged
yamamoto 7:54 AM i tend to think it low-priority
ryu 7:54 AM for networking-midonet?
yamamoto 7:55 AM real bugs are more important
ryu 7:56 AM ok
one question, after the neutron patch is merged
is that going to break networking-midonet at all?
well maybe this should have been a blueprint instead
as it's not technically a bug
yamamoto 7:58 AM i think Q_PLUGIN_CLASS need to be updated for v1
ryu 7:58 AM will set it to low for now
we can revisit in the next meeting how it looks by then, whether we need to give urgent attention
yamamoto 7:59 AM decomposition status for each vendors are usually tracked by bug
ryu 7:59 AM i see, and they are typically set to 'low' priority?
i don't quite understand why this is considered a bug but if that's how it is in neutron, so be it
yamamoto 7:59 AM no idea about priority
ryu 8:00 AM low is 'fix when convenient' so my assumption here is that it doesn't really need to be fixed for liberty
for it to keep working
yamamoto 8:01 AM my understanding is hard deadline is M
ryu 8:01 AM ok we'll keep them as is then
https://bugs.launchpad.net/networking-midonet/+bug/1490921
Neutron change Ia4cad678e6c722ca05821dbdbf05d61523246a86 broke the tests.
https://review.openstack.org/#/c/219216/  looks like we have several test failures
any idea on the cause?
yamamoto 8:03 AM i put a gerrit link on the bug
https://review.openstack.org/#/c/219216/
ryu 8:04 AM ah this one:  https://bugs.launchpad.net/neutron/+bug/1490917
change I5a78d7f32e8ca912016978105221d5f34618af19 broke plugins which calls create_router with a surrounding transaction. eg. networking-midonet.
yamamoto 8:04 AM neutron introduced a new way to manage providers recently
ryu 8:05 AM ok thanks for fixing these
yamamoto 8:05 AM isn't the commit message of the proposed fix clear enough?
if so please vote -1
i'm not sure how 1490917 should be fixed yet
i'll ping armax later
ryu 8:06 AM i was referring to the 1490917 bug not the lbaas test failures
then i found that you added a link in one of the review comments
the lbaas provider issue was never unclear
so it all makes sense now, thanks
ok we should end the meeting as we are over the time limit as usual.  Thanks for your participations! 
ryu 6:59 AM set the channel topic: integration meeting
ryu 6:59 AM @here: hi all
tomoe 7:00 AM hello
aojeam 7:00 AM hi
ryu 7:01 AM let's get the meeting started.  Let's go over the current blueprint and bug status!
blueprints:  https://blueprints.launchpad.net/networking-midonet
let's focus on those that are targeted for Liberty
and see where we are with these
ryu 7:03 AM set the channel topic: devstack clean up for liberty
ryu 7:03 AM https://blueprints.launchpad.net/networking-midonet
https://blueprints.launchpad.net/networking-midonet/+spec/clean-up-devstack-plugin
Clean up devstack's plugin.sh file by decoupling it from the neutron_legacy script of devstack.
we have a blueprint dedicated to fix all the issues that we have with devstack and to prepare for the liberty release
currently we are having issues at the gate as there have recently been changes to Neutron that seemed to break our unit tests
there have been several contributing factors
including changes in neutron that seemed to have broken our unit tests
but there is also another which is the recent change in midonet itself, where the 'v1' architecture code has started getting removed from the master branch
more precisely, the 'midonet-api sub-project has been practically removed, becuase now REST API is served directly from the midonet-cluster sub-project
as a consequence of this, devstack had to be adjusted, so that neutron points to the correct API port, and to start the correct servcies
@yamamoto: has been working on stabilizing the gate and i have also submitted patches to adjust devstack to midonet v2 architecture
this work is still ongoing so i will keep this blueprint open until we get these patches merged
so if anyone is using devstack and seeing errors when running against the master branch of midonet, you may want to get these patches
fixing the gate is the highest priority right now
https://blueprints.launchpad.net/networking-midonet/+spec/midonet-devstackgaterc
To be able to configure devstack gate settings from network-midonet, add devstackgaterc file. This file will be sourced from the jenkins midonet project config file of the openstack infra project.
related, we now got the patch that allows us to configure the tests to run within the networking-midonet project
i will close this blueprint
any comments on the gate/devstack issues?
ryu 7:15 AM set the channel topic: fwaas
ryu 7:15 AM https://blueprints.launchpad.net/networking-midonet/+spec/midonet-fwaas
Implement FWaaS as a plugin in an agent-less way. Also include router insertion extension.
FWaaS support is planned to be included in Liberty.  This requires that midonet supports FWaaS as well.  The patches for the midonet side are still in review, but expected to go in for the 2015.09 release, which is at the end of this month.
there is no update on the plugin side but once the midonet side provides the support, we will try to get the patches in the plugin side in
ryu 7:20 AM set the channel topic: tap-as-a-service
ryu 7:20 AM https://blueprints.launchpad.net/networking-midonet/+spec/midonet-tap-as-a-service
Implement Tap-as-a-Service in MidoNet. https://launchpad.net/tap-as-a-service
the port mirroring feature is merged in midonet, both the agent and the API.  it's missing some tests but they will be submitted soon
no work is done in the neutron side, but i am still hopeful that we can get this in for Liberty
so as it stands now, midonet 2015.09 release will have the port mirroring capability, and the remaining work is to implement the tap-as-a-service driver to integrate with neutron
ryu 7:23 AM set the channel topic: distributed metadata service
ryu 7:24 AM @yamamoto: could you give us a quick update on the metadata service?  This is the last remaining feature that we intend to have it made available for midonet 2015.09
yamamoto 7:24 AM no major changes since the last meeting
patches are still waiting for review
networking-midonet patches are blocked by gate failure you mentioned
i hope midonet-side will be merged soon
ryu 7:26 AM ok thanks, since the midonet release is coming up soon, we should get those merged soon.  I'll also ping the reviewers
let's go over the high priority bugs:  https://bugs.launchpad.net/networking-midonet
ryu 7:27 AM set the channel topic: bug triage
ryu 7:29 AM this one, I believe i can close: https://bugs.launchpad.net/networking-midonet/+bug/1458871  (probably forgot to do so after the last meeting)
according to http://logs.openstack.org/06/184306/1/check/check-tempest-dsvm-networking-midonet/f2d8631/logs/localrc.txt.gz, it doesn't have Q_PLUGIN=midonet. it means the default plugin (ml2) is being used until it's overwritten by midonet's devstack/settings. currently it happens to work because has_neutron_plugin_security_group for ml2 and midonet are identical. note: has_neutron_plugin_security_group is used earlier than "source" phase. i think at least two things need to be fixed: - C...
yamamoto 7:29 AM yes it can be closed
ryu 7:30 AM ok done
https://bugs.launchpad.net/networking-midonet/+bug/1475860  this one, we have not been able to reproduce.
Not sure if related to MNP-176 but appeared just after this issue in the neutron logs. It's an ERROR in the logs so, if it's not a real problem from the functional side, it should be downgraded to WARNING. 2015-07-08 12:12:08.989 7170 ERROR neutron.api.v2.resource [req-deb483c4-86bb-43f5-8cf3-05be240093d6 None] create failed 2015-07-08 12:12:08.989 7170 TRACE neutron.api.v2.resource Traceback (most recent call last): 2015-07-08 12:12:08.989 7170 TRACE neutron.api.v2.resource File "/usr/lib...
it was originally filed in JIRA a while back, and since it has not been a problem, I am going to close this
i believe this bug was already fixed in Juno, but the bug was filed when a juno package that did not have hte fix wa used
we have been running juno for a while without seeing this
yamamoto 7:31 AM it it from a tempest run?
ryu 7:32 AM yes, it failed and then a fix was made
then some time later this test failed in a reported environment
but not since, and i believe that environment did not contain the aforementoined patch
well that is only my guess
@tomoe: do you know if we have ran juno tempest tests? (edited)
or plan to soon?
yamamoto 7:34 AM i think i've seen the error ('None' is not in ['IPv4', 'IPv6']) with non-midonet environment.  i thought it was normal.
ryu 7:35 AM oh as in this is an error from the negative test
ok good point, i will verify it
there was an issue with incompatible ethertype submitted (numerical vs string) before
which I was assuming was the cause but reading more carefully, i think you're right that it's a different issue (or non-issue)
https://bugs.launchpad.net/networking-midonet/+bug/1482080
In devstack settings file for stable/kilo, the midonet branch should be pointing to 'staging/v2015.06' instead of master for tempest tests since the master midonet code will soon become incompatible.
this can be included in part of the devstack clean-up
yamamoto 7:39 AM is it about v1 removal?
https://review.openstack.org/#/c/220887/
ryu 7:40 AM @yamamoto: it was meant to include that and also pinning the plugin to the released midonet.  Thanks for that patch.  Let's use the patch for this ticket
yamamoto 7:41 AM is staging is better than stable?
ryu 7:42 AM good question, it's hard to say.  Staging gets bug fix backports, and stable gets these only if new midonet is released (if at all)
stable is created from staging
i think stable is fine
let's keep it that way
it's what users use
https://bugs.launchpad.net/networking-midonet/+bug/1475861  I'm going to change this to a blueprint.  Keystone v3 support is a new feature not a bug.
Error seen in the Red Hat dashboard after enabling keystone v3 in horizon: it appears that Horizon is making a call: get_version_from_service(service) and it's trying to parse the endpoints of the service, and at least for the midonet service the array of endpoints is empty and that throws an error: IndexError: list index out of range Extract from the request: ```Environment: Request Method: GET Request URL: http://1.2.3.4/dashboard/admin/info/ Django Version: 1.6.5 Python Version: 2.7.5...
https://bugs.launchpad.net/networking-midonet/+bug/1475862
This is not a blocker, but we should definitely look at it. The test setUpClass (tempest.api.network.admin.test_lbaas_agent_scheduler LBaaSAgentSchedulerTestJSON) FAIL fails because our plugin reports the following supported extensions: root@jenkins-centos7-kilo-controller ~(keystone_admin)$ neutron ext-list +-----------------------+---------------------------------+ | alias | name | +----------------------...
i have not had chance to verify this, but will do so soon
but I believe this is already fixed as noted in the comment
we should already be skipping this test as tempest tests are passing
https://bugs.launchpad.net/networking-midonet/+bug/1477377 this is alos fixed, but I will update with more detailed description and close it
for the latest version of devmido, neutron importer is turned off by default.
https://bugs.launchpad.net/networking-midonet/+bug/1490852
this bug tracks the status of decomposition phase2 for midonet plugin
i'm going to set this to 'high' priority
thanks @yamamoto for the patch and looks like it's close to getting merged
yamamoto 7:54 AM i tend to think it low-priority
ryu 7:54 AM for networking-midonet?
yamamoto 7:55 AM real bugs are more important
ryu 7:56 AM ok
one question, after the neutron patch is merged
is that going to break networking-midonet at all?
well maybe this should have been a blueprint instead
as it's not technically a bug
yamamoto 7:58 AM i think Q_PLUGIN_CLASS need to be updated for v1
ryu 7:58 AM will set it to low for now
we can revisit in the next meeting how it looks by then, whether we need to give urgent attention
yamamoto 7:59 AM decomposition status for each vendors are usually tracked by bug
ryu 7:59 AM i see, and they are typically set to 'low' priority?
i don't quite understand why this is considered a bug but if that's how it is in neutron, so be it
yamamoto 7:59 AM no idea about priority
ryu 8:00 AM low is 'fix when convenient' so my assumption here is that it doesn't really need to be fixed for liberty
for it to keep working
yamamoto 8:01 AM my understanding is hard deadline is M
ryu 8:01 AM ok we'll keep them as is then
https://bugs.launchpad.net/networking-midonet/+bug/1490921
Neutron change Ia4cad678e6c722ca05821dbdbf05d61523246a86 broke the tests.
https://review.openstack.org/#/c/219216/  looks like we have several test failures
any idea on the cause?
yamamoto 8:03 AM i put a gerrit link on the bug
https://review.openstack.org/#/c/219216/
ryu 8:04 AM ah this one:  https://bugs.launchpad.net/neutron/+bug/1490917
change I5a78d7f32e8ca912016978105221d5f34618af19 broke plugins which calls create_router with a surrounding transaction. eg. networking-midonet.
yamamoto 8:04 AM neutron introduced a new way to manage providers recently
ryu 8:05 AM ok thanks for fixing these
yamamoto 8:05 AM isn't the commit message of the proposed fix clear enough?
if so please vote -1
i'm not sure how 1490917 should be fixed yet
i'll ping armax later
ryu 8:06 AM i was referring to the 1490917 bug not the lbaas test failures
then i found that you added a link in one of the review comments
the lbaas provider issue was never unclear
so it all makes sense now, thanks
ok we should end the meeting as we are over the time limit as usual.  Thanks for your participations! 
ryu 6:59 AM set the channel topic: integration meeting
ryu 6:59 AM @here: hi all
tomoe 7:00 AM hello
aojeam 7:00 AM hi
ryu 7:01 AM let's get the meeting started.  Let's go over the current blueprint and bug status!
blueprints:  https://blueprints.launchpad.net/networking-midonet
let's focus on those that are targeted for Liberty
and see where we are with these
ryu 7:03 AM set the channel topic: devstack clean up for liberty
ryu 7:03 AM https://blueprints.launchpad.net/networking-midonet
https://blueprints.launchpad.net/networking-midonet/+spec/clean-up-devstack-plugin
Clean up devstack's plugin.sh file by decoupling it from the neutron_legacy script of devstack.
we have a blueprint dedicated to fix all the issues that we have with devstack and to prepare for the liberty release
currently we are having issues at the gate as there have recently been changes to Neutron that seemed to break our unit tests
there have been several contributing factors
including changes in neutron that seemed to have broken our unit tests
but there is also another which is the recent change in midonet itself, where the 'v1' architecture code has started getting removed from the master branch
more precisely, the 'midonet-api sub-project has been practically removed, becuase now REST API is served directly from the midonet-cluster sub-project
as a consequence of this, devstack had to be adjusted, so that neutron points to the correct API port, and to start the correct servcies
@yamamoto: has been working on stabilizing the gate and i have also submitted patches to adjust devstack to midonet v2 architecture
this work is still ongoing so i will keep this blueprint open until we get these patches merged
so if anyone is using devstack and seeing errors when running against the master branch of midonet, you may want to get these patches
fixing the gate is the highest priority right now
https://blueprints.launchpad.net/networking-midonet/+spec/midonet-devstackgaterc
To be able to configure devstack gate settings from network-midonet, add devstackgaterc file. This file will be sourced from the jenkins midonet project config file of the openstack infra project.
related, we now got the patch that allows us to configure the tests to run within the networking-midonet project
i will close this blueprint
any comments on the gate/devstack issues?
ryu 7:15 AM set the channel topic: fwaas
ryu 7:15 AM https://blueprints.launchpad.net/networking-midonet/+spec/midonet-fwaas
Implement FWaaS as a plugin in an agent-less way. Also include router insertion extension.
FWaaS support is planned to be included in Liberty.  This requires that midonet supports FWaaS as well.  The patches for the midonet side are still in review, but expected to go in for the 2015.09 release, which is at the end of this month.
there is no update on the plugin side but once the midonet side provides the support, we will try to get the patches in the plugin side in
ryu 7:20 AM set the channel topic: tap-as-a-service
ryu 7:20 AM https://blueprints.launchpad.net/networking-midonet/+spec/midonet-tap-as-a-service
Implement Tap-as-a-Service in MidoNet. https://launchpad.net/tap-as-a-service
the port mirroring feature is merged in midonet, both the agent and the API.  it's missing some tests but they will be submitted soon
no work is done in the neutron side, but i am still hopeful that we can get this in for Liberty
so as it stands now, midonet 2015.09 release will have the port mirroring capability, and the remaining work is to implement the tap-as-a-service driver to integrate with neutron
ryu 7:23 AM set the channel topic: distributed metadata service
ryu 7:24 AM @yamamoto: could you give us a quick update on the metadata service?  This is the last remaining feature that we intend to have it made available for midonet 2015.09
yamamoto 7:24 AM no major changes since the last meeting
patches are still waiting for review
networking-midonet patches are blocked by gate failure you mentioned
i hope midonet-side will be merged soon
ryu 7:26 AM ok thanks, since the midonet release is coming up soon, we should get those merged soon.  I'll also ping the reviewers
let's go over the high priority bugs:  https://bugs.launchpad.net/networking-midonet
ryu 7:27 AM set the channel topic: bug triage
ryu 7:29 AM this one, I believe i can close: https://bugs.launchpad.net/networking-midonet/+bug/1458871  (probably forgot to do so after the last meeting)
according to http://logs.openstack.org/06/184306/1/check/check-tempest-dsvm-networking-midonet/f2d8631/logs/localrc.txt.gz, it doesn't have Q_PLUGIN=midonet. it means the default plugin (ml2) is being used until it's overwritten by midonet's devstack/settings. currently it happens to work because has_neutron_plugin_security_group for ml2 and midonet are identical. note: has_neutron_plugin_security_group is used earlier than "source" phase. i think at least two things need to be fixed: - C...
yamamoto 7:29 AM yes it can be closed
ryu 7:30 AM ok done
https://bugs.launchpad.net/networking-midonet/+bug/1475860  this one, we have not been able to reproduce.
Not sure if related to MNP-176 but appeared just after this issue in the neutron logs. It's an ERROR in the logs so, if it's not a real problem from the functional side, it should be downgraded to WARNING. 2015-07-08 12:12:08.989 7170 ERROR neutron.api.v2.resource [req-deb483c4-86bb-43f5-8cf3-05be240093d6 None] create failed 2015-07-08 12:12:08.989 7170 TRACE neutron.api.v2.resource Traceback (most recent call last): 2015-07-08 12:12:08.989 7170 TRACE neutron.api.v2.resource File "/usr/lib...
it was originally filed in JIRA a while back, and since it has not been a problem, I am going to close this
i believe this bug was already fixed in Juno, but the bug was filed when a juno package that did not have hte fix wa used
we have been running juno for a while without seeing this
yamamoto 7:31 AM it it from a tempest run?
ryu 7:32 AM yes, it failed and then a fix was made
then some time later this test failed in a reported environment
but not since, and i believe that environment did not contain the aforementoined patch
well that is only my guess
@tomoe: do you know if we have ran juno tempest tests? (edited)
or plan to soon?
yamamoto 7:34 AM i think i've seen the error ('None' is not in ['IPv4', 'IPv6']) with non-midonet environment.  i thought it was normal.
ryu 7:35 AM oh as in this is an error from the negative test
ok good point, i will verify it
there was an issue with incompatible ethertype submitted (numerical vs string) before
which I was assuming was the cause but reading more carefully, i think you're right that it's a different issue (or non-issue)
https://bugs.launchpad.net/networking-midonet/+bug/1482080
In devstack settings file for stable/kilo, the midonet branch should be pointing to 'staging/v2015.06' instead of master for tempest tests since the master midonet code will soon become incompatible.
this can be included in part of the devstack clean-up
yamamoto 7:39 AM is it about v1 removal?
https://review.openstack.org/#/c/220887/
ryu 7:40 AM @yamamoto: it was meant to include that and also pinning the plugin to the released midonet.  Thanks for that patch.  Let's use the patch for this ticket
yamamoto 7:41 AM is staging is better than stable?
ryu 7:42 AM good question, it's hard to say.  Staging gets bug fix backports, and stable gets these only if new midonet is released (if at all)
stable is created from staging
i think stable is fine
let's keep it that way
it's what users use
https://bugs.launchpad.net/networking-midonet/+bug/1475861  I'm going to change this to a blueprint.  Keystone v3 support is a new feature not a bug.
Error seen in the Red Hat dashboard after enabling keystone v3 in horizon: it appears that Horizon is making a call: get_version_from_service(service) and it's trying to parse the endpoints of the service, and at least for the midonet service the array of endpoints is empty and that throws an error: IndexError: list index out of range Extract from the request: ```Environment: Request Method: GET Request URL: http://1.2.3.4/dashboard/admin/info/ Django Version: 1.6.5 Python Version: 2.7.5...
https://bugs.launchpad.net/networking-midonet/+bug/1475862
This is not a blocker, but we should definitely look at it. The test setUpClass (tempest.api.network.admin.test_lbaas_agent_scheduler LBaaSAgentSchedulerTestJSON) FAIL fails because our plugin reports the following supported extensions: root@jenkins-centos7-kilo-controller ~(keystone_admin)$ neutron ext-list +-----------------------+---------------------------------+ | alias | name | +----------------------...
i have not had chance to verify this, but will do so soon
but I believe this is already fixed as noted in the comment
we should already be skipping this test as tempest tests are passing
https://bugs.launchpad.net/networking-midonet/+bug/1477377 this is alos fixed, but I will update with more detailed description and close it
for the latest version of devmido, neutron importer is turned off by default.
https://bugs.launchpad.net/networking-midonet/+bug/1490852
this bug tracks the status of decomposition phase2 for midonet plugin
i'm going to set this to 'high' priority
thanks @yamamoto for the patch and looks like it's close to getting merged
yamamoto 7:54 AM i tend to think it low-priority
ryu 7:54 AM for networking-midonet?
yamamoto 7:55 AM real bugs are more important
ryu 7:56 AM ok
one question, after the neutron patch is merged
is that going to break networking-midonet at all?
well maybe this should have been a blueprint instead
as it's not technically a bug
yamamoto 7:58 AM i think Q_PLUGIN_CLASS need to be updated for v1
ryu 7:58 AM will set it to low for now
we can revisit in the next meeting how it looks by then, whether we need to give urgent attention
yamamoto 7:59 AM decomposition status for each vendors are usually tracked by bug
ryu 7:59 AM i see, and they are typically set to 'low' priority?
i don't quite understand why this is considered a bug but if that's how it is in neutron, so be it
yamamoto 7:59 AM no idea about priority
ryu 8:00 AM low is 'fix when convenient' so my assumption here is that it doesn't really need to be fixed for liberty
for it to keep working
yamamoto 8:01 AM my understanding is hard deadline is M
ryu 8:01 AM ok we'll keep them as is then
https://bugs.launchpad.net/networking-midonet/+bug/1490921
Neutron change Ia4cad678e6c722ca05821dbdbf05d61523246a86 broke the tests.
https://review.openstack.org/#/c/219216/  looks like we have several test failures
any idea on the cause?
yamamoto 8:03 AM i put a gerrit link on the bug
https://review.openstack.org/#/c/219216/
ryu 8:04 AM ah this one:  https://bugs.launchpad.net/neutron/+bug/1490917
change I5a78d7f32e8ca912016978105221d5f34618af19 broke plugins which calls create_router with a surrounding transaction. eg. networking-midonet.
yamamoto 8:04 AM neutron introduced a new way to manage providers recently
ryu 8:05 AM ok thanks for fixing these
yamamoto 8:05 AM isn't the commit message of the proposed fix clear enough?
if so please vote -1
i'm not sure how 1490917 should be fixed yet
i'll ping armax later
ryu 8:06 AM i was referring to the 1490917 bug not the lbaas test failures
then i found that you added a link in one of the review comments
the lbaas provider issue was never unclear
so it all makes sense now, thanks
ok we should end the meeting as we are over the time limit as usual.  Thanks for your participations! 
```
### 2015-10-06
```
ryu [4:00 PM] 
set the channel topic: integration meeting

ryu [4:00 PM] 
@here: hi everyone

yamamoto [4:00 PM] 
hi

ryu [4:00 PM] 
I apologize for not sending out a reminder today

ryu [4:00 PM]
or earlier

ryu [4:01 PM]
will not forget next time

ryu [4:01 PM]
Let's go over the statuses of features and bugs

ryu [4:02 PM] 
set the channel topic: Liberty Support

ryu [4:03 PM] 
Since the liberty release is happening in Neutron right now, we should agree on the release plan for networking-midonet ASAP

ryu [4:03 PM]
@yamamoto: has been doing quite a bit of work to prepare for Liberty, thank you!

ryu [4:03 PM]
we need to cut the stable branch about the same time as neutron, and they have already done so

ryu [4:05 PM]
the only feature remaining was FWaaS, which was merged, though there are two patches I would like to merge for it, one bug fix (https://review.openstack.org/#/c/231316/) and one devstack support (https://review.openstack.org/#/c/230864/)    The former is in review and got +2 but perhaps I should add an additional comment based on @yamamoto 's review comment

ryu [4:05 PM]
so I will do that immediately after the meeting

ryu [4:06 PM]
the devstack support, i will also address the remaining comment and submit right after the meeting

yamamoto [4:07 PM] 
are you going to talk with fwaas folks about the way your plugin (ab)uses rpc api?

ryu [4:07 PM] 
@yamamoto: @joe do you know of there other patches that we should wait for before creating the stable/liberty branch?

ryu [4:07 PM]
@yamamoto: yes, I will do that

ryu [4:08 PM]
there is a bug ticket (https://bugs.launchpad.net/neutron/+bug/1500960) for it, so I'll start a conversation there
The FwaaS code is tightly coupled to the L3 agent, which is a concern because in CI we need to eliminate circular dependencies.

yamamoto [4:09 PM] 
isn't it about agent impl?

ryu [4:11 PM] 
i see that as related because the reason why i had to do what i did was because of this strong coupling.  I dont' see much comment on the ticket but if they are thinking about removing references to 'agent' in the plugin

ryu [4:11 PM]
i think we can implement using it that way (as a driver of FWaaS)

yamamoto [4:11 PM] 
i wanted to revive tempest jobs before branching but mostly gave up. :simple_smile:

yamamoto [4:13 PM]
freescale fwass plugin works in a similar way to ours so probably we can coordinate.

ryu [4:13 PM] 
@yamamoto: thanks i will look at that

jorju [4:13 PM] 
sorry if my question is out of scope … shouldn’t we be using latest tempest (Liberty) tests ?

yamamoto [4:14 PM] 
@jorju: i'm not sure if i understand question.  tempest is branchless.  ie doesn't have stable branches.

jorju [4:14 PM] 
@ryu: @xavi.leon @tomoe AFAIK our tempest is not quite up-to-date

ryu [4:15 PM] 
@jorju: there are no 'liberty' tests, but we will be using the latest tempest tests at the gate against the Liberty codebase

xavi.leon [4:15 PM] 
joined #meetings by invitation from @jorju

jorju [4:15 PM] 
"latest tempest tests at the gate against the Liberty codebase” —> yes, that’s what i meant

yamamoto [4:15 PM] 
"our tempest"?  i was talking about tempest jobs running on openstack infra.  it uses tempest master.

ryu [4:15 PM] 
@jorju: in the openstack infra, we do not run our custom tempest tests

jorju [4:15 PM] 
tempest master —> that’s what i wanted to confirm :simple_smile: thanks

ryu [4:15 PM] 
@jorju: ok

jorju [4:16 PM] 
thanks @yamamoto @ryu  sorry for the interruption

ryu [4:16 PM] 
np!

ryu [4:17 PM]
@yamamoto: so for enabling tempest tests, i guess we'll just wait for mitaka then?

ryu [4:17 PM]
do you think it's worth waiting a few more days for it?

yamamoto [4:17 PM] 
i think so yes

ryu [4:18 PM] 
ok, otherwise, we have to re-submit to run against stable/liberty right?

yamamoto [4:18 PM] 
basically we are waiting for feedback from infra folks.

yamamoto [4:18 PM]
re-submit what?

ryu [4:18 PM] 
the job configuration to run tempest tests

yamamoto [4:19 PM] 
job configuration doesn't need updates for liberty iirc

ryu [4:19 PM] 
do we not have to explicitly tell it to run against the new stable/liberty branch

yamamoto [4:19 PM] 
i haven't checked though

ryu [4:19 PM] 
oh ok got it

yamamoto [4:19 PM] 
it just excludes old stable branches

ryu [4:20 PM] 
ok so let's wait so that we can check that our master is actually functional

ryu [4:21 PM]
I don't think there is anything else we are blocked on

yamamoto [4:21 PM] 
depending on infra feedback, we might have to set up maven mirror.  do you have any idea how difficult it is?

ryu [4:21 PM] 
we used to do that but we got rid of it, and not sure if we want to go down that path again

ryu [4:22 PM]
it's not difficult but it's not my decision either

ryu [4:22 PM] 
set the channel topic: tempest-gate

yamamoto [4:23 PM] 
we == midokura private ci?

ryu [4:24 PM] 
yeah, before midonet was open sourced

ryu [4:24 PM]
Could you refresh my memory on the objections from the openstack infra team with the we set it up?  Even after you updated the devstack plugin to do git clone directly, do you think there are more resistance?

yamamoto [4:25 PM] 
well, ideally we should not rely on external network at all.

yamamoto [4:25 PM]
ie don't pull anything from internet.

yamamoto [4:26 PM]
i'm not sure how much infra team want us right now though.

ryu [4:26 PM] 
and they are ok as long as we pull from internally served repos

yamamoto [4:26 PM] 
as there are other jobs currently relying on external network

yamamoto [4:27 PM]
eg. odl, ovn, etc

ryu [4:27 PM] 
yeah, are they planning to enforce this upon all of these projects?

yamamoto [4:28 PM] 
no idea.   my impression is we were just unlucky.

ryu [4:28 PM] 
doh!

yamamoto [4:29 PM] 
the topic of relevant changes (volkswagen) tells something.

ryu [4:29 PM] 
that's disturbing

ryu [4:29 PM]
ok well thanks for sharing that, good to know.  I supppose there is not much we can do but to wait for their feedback

ryu [4:30 PM]
let's keep going then

ryu [4:30 PM] 
set the channel topic: tap-as-a-service

ryu [4:30 PM] 
@yamamoto: we chatted about potentially reviving the project by lending our hands for mitaka

ryu [4:31 PM]
I have noticed that the project was proposed to be part of OpenStack but in the current state, it would not be accepted

ryu [4:31 PM]
mainly due to missing unit tests

ryu [4:31 PM]
is that the accurate state right now?

yamamoto [4:31 PM] 
yes.

yamamoto [4:32 PM]
i wrote some tests and they are merged.  i hope taas folks will start writing tests too.

ryu [4:32 PM] 
wow you are fast!

ryu [4:33 PM]
well that's a great way to get the movement (re)started!  thanks for that

ryu [4:33 PM]
ok let's revisit in the next meeting then

yamamoto [4:34 PM] 
my impression is they are slow but keep moving in their pace.

ryu [4:36 PM] 
ok at least they are still active, maybe your super fast pace will help improve their pace

ryu [4:36 PM]
i think that's all the features that we are currently active on.  let's quickly go over the bugs

ryu [4:36 PM] 
set the channel topic: Bugs

ryu [4:36 PM] 
https://launchpad.net/networking-midonet

ryu [4:36 PM]
oops

ryu [4:37 PM]
https://bugs.launchpad.net/networking-midonet

ryu [4:38 PM]
https://bugs.launchpad.net/networking-midonet/+bug/1475860  -> my fault, i have not investigated
Not sure if related to MNP-176 but appeared just after this issue in the neutron logs. It's an ERROR in the logs so, if it's not a real problem from the functional side, it should be downgraded to WARNING. 2015-07-08 12:12:08.989 7170 ERROR neutron.api.v2.resource [req-deb483c4-86bb-43f5-8cf3-05be240093d6 None] create failed 2015-07-08 12:12:08.989 7170 TRACE neutron.api.v2.resource Traceback (most recent call last): 2015-07-08 12:12:08.989 7170 TRACE neutron.api.v2.resource File "/usr/lib...

ryu [4:38 PM]
because I am confident that this is something we fixed (but my confidence is very unreliable often)

ryu [4:39 PM]
so i'll look at it

yamamoto [4:39 PM] 
how about making it incomplete for now?

ryu [4:40 PM] 
oh yeah about yoru last comment, yeah you're right, it was that we actually had a bug related to this in one of the previous releases.

ryu [4:40 PM]
but i am fairly certain this is no longer the caes

ryu [4:40 PM]
@yamamoto: good idea

ryu [4:42 PM]
https://bugs.launchpad.net/networking-midonet/+bug/1475952  -> port security extension for kilo
Port security was blocked from getting merged to kilo due to CI issues at the time, and need to backport it to stable/kilo.

ryu [4:42 PM]
@yamamoto: I don't have high hopes for this one but thanks for trying

ryu [4:45 PM]
https://bugs.launchpad.net/networking-midonet/+bug/1482080   -> this one, we are just waiting for the stable maintainers to accept
In devstack settings file for stable/kilo, the midonet branch should be pointing to 'staging/v2015.06' instead of master for tempest tests since the master midonet code will soon become incompatible.

ryu [4:47 PM]
https://bugs.launchpad.net/networking-midonet/+bug/1486943  -> this one, I am not sure what the best way to handle is
Currently, arbitrary string goes through the API and users would not notice an error if they have a typo.

ryu [4:47 PM]
i think what we need to do is fix horizon

ryu [4:48 PM]
to allow custom network types - currently it lets you choose which known ones appear in its configuration file, but does not let you specify custom ones

ryu [4:48 PM]
but it's more complicated than that because horizon also needs to know what fields to display for these custom types (seg ID?  phy net?)

ryu [4:49 PM]
maybe one thing we can do is set the 'network' in an error state until we patch horizon

ryu [4:51 PM]
since the 'correct' solution is undecided yet, I will comment my proposed solution on this ticket and we can carry the discussion there

yamamoto [4:51 PM] 
error state?  is it any better than rejecting request?

ryu [4:54 PM] 
the issue is that for external network creation, horizon always sets it to something

ryu [4:54 PM]
so if we reject, you can never create any external network (or admin-owned network) from horizon

ryu [4:54 PM]
but yeah setting it to error state doesn't proalby help

ryu [4:54 PM]
since you can't update it

ryu [4:56 PM]
so with ML2, we need it to be a MidoNet type as well

ryu [4:56 PM]
so maybe what we can do is:  1. treat LOCAL as 'midonet' type  temporarily   2. force neutron-cli for UPLINK type

ryu [4:57 PM]
and reject anything other than 'midonet', 'uplink' or 'local'

yamamoto [4:58 PM] 
i don't think we can do 1. at ml2 mech-driver level cleanly

ryu [4:59 PM] 
because other drivers will interpret it as LOCAL?

yamamoto [4:59 PM] 
sure

yamamoto [4:59 PM]
is it too difficult to fix horizon?

ryu [4:59 PM] 
no i don't think it's hard, though I have only briefly looked at it

ryu [5:00 PM]
i think that's something we must do for mitaka

ryu [5:00 PM]
i'll create a bug issue for it

ryu [5:01 PM]
ok we're running out of time, so the last high priority bug is the one blocking FWaaS: https://bugs.launchpad.net/networking-midonet/+bug/1503130
MN FWaaS plugin must explicitly set the FWaaS extensions path for the extensions to be loaded properly on the Neutron server start.

ryu [5:01 PM]
i will upload a new patch to better clarify the patch, and once merged, will close

ryu [5:03 PM]
we have a list of bugs to triage, so I will do that after the meeting (with help from @yamamoto @joe and others)

ryu [5:05 PM]
Soon, I will send out an email where I want to propose something like a Bug watcher that we rotate

ryu [5:05 PM]
to triage and alert on high/critical bugs

yamamoto [5:05 PM] 
as neutron does?

ryu [5:05 PM] 
yeah i think it's a good idea to follow what they do

ryu [5:06 PM]
of course the list is much smaller for us

ryu [5:07 PM]
we could also have a separate bug triage meeting since it's a small list.  But I figured we might as well start the same way as neutron

yamamoto [5:08 PM] 
ok, let's discuss it via email

ryu [5:08 PM] 
thanks for your participation @yamamoto and will make sure to announce the meeting next time so that we get more participants

ryu [5:09 PM]
have a good day!

yamamoto [5:09 PM] 
thank you

```
### 2015-10-20
```
ryu [4:02 PM] 
set the channel topic: integration meetings

ryu [4:03 PM] 
@here: hi everyone

yamamoto [4:03 PM] 
hi

ryu [4:03 PM] 
there are several major topics I want to discuss today:  1. Liberty release   2. FWaaS  3.  High priority bugs  4. anything anyone wants to raise

ryu [4:04 PM] 
set the channel topic: liberty release

ryu [4:05 PM] 
I would like to set a tentative date on when we plan to cut the stable/liberty branch

ryu [4:05 PM]
and what the criteria should be to do so

ryu [4:06 PM]
it would be great if we could do so before/during the Summit but that might be too rushed

yamamoto [4:06 PM] 
how about just releasing and branching "right now"?  there are no major problems on master as far as i know.

yamamoto [4:06 PM]
the lack of CI is unfortunate though.

ryu [4:08 PM] 
@yamamoto: I was thinking we should do the following:  1. verify that FWaaS is not completely broken  2. major bugs resolved

ryu [4:08 PM]
and yeah the lack of CI is worrisome

yamamoto [4:08 PM] 
i'm sure fwaas is not completely broken.

ryu [4:08 PM] 
i am afraid that once we create the stable branch, it will be difficult to merge fixes

ryu [4:09 PM]
ok fair enough, if you feel confident about it, i'm all for it

yamamoto [4:09 PM] 
at least this test passes  https://review.openstack.org/#/c/236890/

ryu [4:09 PM] 
great news!

galo [4:10 PM] 
I am here

ryu [4:10 PM] 
hi @galo

ryu [4:11 PM]
let's quickly go over FWaaS then

ryu [4:11 PM]
and then the high prio bugs so that we can agree on the date to create the stable branch based on that

ryu [4:11 PM] 
set the channel topic: fwaas

ryu [4:12 PM] 
@yamamoto: thanks for submitting the scenario tests for fwaas.   I feel much better now that I know that it passed with midonet

yamamoto [4:12 PM] 
the coverage is very low though.

ryu [4:12 PM] 
right

ryu [4:13 PM]
are all the API/scenario FWaaS tests moving to the FWaaS project?

yamamoto [4:13 PM] 
for longer term, yes.

ryu [4:13 PM] 
well i guess it's not 'moving' as scenario nver existed

ryu [4:14 PM]
ok sounds like a good move to me.  Are these tests currently invoked in the openstack gate?

yamamoto [4:14 PM] 
no.  we need another job.

ryu [4:14 PM] 
i see

yamamoto [4:14 PM] 
https://review.openstack.org/#/c/237376/

yamamoto [4:15 PM]
it's for scenario tests.  what to do for api tests is probably more controversial.

ryu [4:16 PM] 
thanks for that info.  why is it controversial?  Do some folks think they should remain elsewhere?

yamamoto [4:16 PM] 
it currently lives in neutron repo and run as a part of neutron job.

yamamoto [4:16 PM]
someone might want to keep it.

yamamoto [4:17 PM]
others might think it's cleaner to run it a separate fwaas job.  (i'm in this camp)

yamamoto [4:17 PM]
co-gating surely has a merit of better coverage though.

ryu [4:18 PM] 
i too think it's better to separate

ryu [4:18 PM]
ok so as far as FWaaS is concerned, it does not seem to be a blocker for the liberty release.  Let's look at the high priority bugs

yamamoto [4:19 PM] 
sure

ryu [4:19 PM] 
set the channel topic: bugs

ryu [4:19 PM] 
https://bugs.launchpad.net/networking-midonet

ryu [4:19 PM]
we have a confirmed high priority bug:  https://bugs.launchpad.net/networking-midonet/+bug/1486943
Currently, arbitrary string goes through the API and users would not notice an error if they have a typo.

ryu [4:20 PM]
that @tomoe submitted

ryu [4:21 PM]
this was just workaround so that admin can still create external nets from horizon with ML2

ryu [4:21 PM]
but now that I look at it, i don't think this workaround should be there because for ML2, i think we just have to force users to create using CLI

ryu [4:22 PM]
my reasoning is that you have to pick 'midonet' network type for all networks backed by midonet

ryu [4:22 PM]
which is not available in horizon anyway (yet)

ryu [4:23 PM]
but i don't know it still sounds like bad user experience too

ryu [4:24 PM]
the problem is not restricted to ML2 actually, it's for provider net extension

ryu [4:25 PM]
@yamamoto: when this workaround was created, I don't think 'midonet' network type existed

ryu [4:25 PM]
now that we have 'midonet' network type, all networks should be set to that (non uplink ones)

yamamoto [4:25 PM] 
yes, midonet type was introduced for ml2.

ryu [4:26 PM] 
do you think even for monolithic we should be setting network types to 'midonet' by default?

ryu [4:27 PM]
so instead of logging, we set to midonet here

yamamoto [4:27 PM] 
what's the motivation?

ryu [4:27 PM] 
because currently without setting it to something, we have this bug where user can send any type

ryu [4:27 PM]
but we don't reject

ryu [4:28 PM]
so i'm wondering, if setting to 'midonet' which is a valid type (and the only type we support) when unknown/unsupported types were passed in, would be better

yamamoto [4:29 PM] 
well currently there are effectively two types.

yamamoto [4:29 PM]
1. uplink and 2. no provider network

yamamoto [4:29 PM]
your suggestion is to call the latter "midonet", right?

ryu [4:29 PM] 
right

yamamoto [4:30 PM] 
i don't see how it can solve the bug.

ryu [4:31 PM] 
it's just to make it more obvious, but doesn't solve the bug

ryu [4:31 PM]
but we do set it to None

ryu [4:31 PM]
now that i look closely

ryu [4:31 PM]
so i guess it's the same

yamamoto [4:33 PM] 
the point of the kludge was to accept whatever horizon can specify (eg. local) and map it to None (or you can call it midonet) right?

ryu [4:33 PM] 
yeah so it's effectively donig the same

ryu [4:33 PM]
basically not accepting any other type except uplink

ryu [4:33 PM]
so if this were a high priority bug and needs a fixin', it basically requires a validation

yamamoto [4:34 PM] 
we can restrict the kludge to accept only None, uplink, and whatever horizon might send us (local, ...)

yamamoto [4:34 PM]
ie we can reject "uplikn" which is probabaly a typo.

ryu [4:35 PM] 
when horizon accepts the patch to include 'midonet'

ryu [4:35 PM]
do you think we should accept only midonet in that case?

yamamoto [4:36 PM] 
probably.

yamamoto [4:36 PM]
ie. None, midonet, uplink.

ryu [4:36 PM] 
ok i'll update the bug ticket.  Your suggestion sounds good

ryu [4:36 PM]
let's accept the well-known types and raise an exception on anything else

yamamoto [4:37 PM] 
assign it me.

ryu [4:37 PM] 
great thanks

ryu [4:38 PM]
the next one is regarding package dependency:  https://bugs.launchpad.net/networking-midonet/+bug/1506720
neutron-lbaas/fwaas should be specified in the networking-midonet package as dependency

ryu [4:38 PM]
i have started on this

ryu [4:38 PM]
it's just adding python-neutron-lbaas (and fwaas) as dependencies

ryu [4:38 PM]
so i'll continue with this one and it's not related to the release of liberty code

yamamoto [4:39 PM] 
the relevant code is now in another repository?

ryu [4:40 PM] 
we maintain separate repos for packaging:  https://github.com/midonet/networking-midonet-ubuntu (and equivalent for RH)

GitHub
midonet/networking-midonet-ubuntu
Contribute to networking-midonet-ubuntu development by creating an account on GitHub.

ryu [4:40 PM]
oh but it needs to be in setup too doesn't it

ryu [4:40 PM]
i mean requirements

ryu [4:41 PM]
i was seeing this task as adding dependencies on the deb/rpm packages

ryu [4:41 PM]
well requirements.txt already has entries i geuss

yamamoto [4:41 PM] 
yes

yamamoto [4:42 PM]
```-e git://git.openstack.org/openstack/neutron-fwaas.git@master#egg=neutron-fwaas
-e git://git.openstack.org/openstack/neutron-lbaas.git@master#egg=neutron-lbaas
```

ryu [4:42 PM] 
cool, so i think this is a packaging-specific task

ryu [4:43 PM]
one last bug:  https://bugs.launchpad.net/networking-midonet/+bug/1507651  just submitted
New supported features in last unstable version of the kilo plugin 2015.1.1.2.0-1~rc0 such as port_security cause backwards incompatibility with stable version of kilo plugin 2015.1.0. E.g. neutron-server logs: 2015-10-19 11:23:23.722 29190 ERROR neutron.api.v2.resource [req-007bd588-78a5-4cdd-a893-7522c1820edc ] index failed 2015-10-19 11:23:23.722 29190 TRACE neutron.api.v2.resource Traceback (most recent call last): 2015-10-19 11:23:23.722 29190 TRACE neutron.api.v2.resource File "/us...

joe [4:44 PM] 
I just saw this issue

yamamoto [4:44 PM] 
i wonder what he did for midonet side (backend)

ryu [4:45 PM] 
i can ask for more info, like midonet logs

yamamoto [4:46 PM] 
v1->v2 migration path is still being worked on, right?

ryu [4:46 PM] 
yeah

ryu [4:47 PM]
looks like it failed on `get_networks` which doesn't like it would have anything to do with midonet

ryu [4:47 PM]
i think we need more info before deciding on the severity

ryu [4:47 PM]
@joe: are you already looking at this?

joe [4:48 PM] 
@ryu: no

joe [4:48 PM]
i didn't have any plan for this one so far

ryu [4:48 PM] 
ok i can take it

ryu [4:49 PM]
so that just about covers the potential release blockers.

ryu [4:50 PM]
sounds like we can still go ahead and create stable/liberty at the end of this week

ryu [4:50 PM]
we can still fix them after we cut the stable as well if we are not done

ryu [4:51 PM]
but how about Thursday or Friday?

yamamoto [4:51 PM] 
we lack db migration for port-sec addition?

ryu [4:52 PM] 
i don't see any migration script for port sec but not sure if that's necessary either

ryu [4:52 PM]
@joe: any idea on that?

ryu [4:53 PM]
did you have to manipulate DB for port sec?

yamamoto [4:53 PM] 
the backtrace seems complaining about port-sec tables not being filled

ryu [4:53 PM] 
oh the existing data

ryu [4:54 PM]
the table is there but not for the pre-existing ports

joe [4:54 PM] 
ohhhhh

ryu [4:54 PM] 
if that causes an error, then it would fail on all upgrades i guess

joe [4:55 PM] 
this sounds familiar

joe [4:55 PM]
wasn't there another extension that had roughly the same issue?

ryu [4:56 PM] 
i do remember seeing something similar, maybe it was this but was never addressed?

ryu [4:56 PM]
and this affects juno -> kilo upgrade too

joe [4:56 PM] 
one thing we can do is assume the default value if the data doesn't exist

ryu [4:56 PM] 
i kind of remember this very conversation...

ryu [4:57 PM]
but i guess we never did it?

joe [4:57 PM] 
for some reason i thought the previous conversation had to do with routers

ryu [4:57 PM] 
ok well let's agree on the priority

ryu [4:57 PM]
i think this is fairly high as it prevents all upgrades, any one disagrees?

yamamoto [4:58 PM] 
i agree

ryu [4:59 PM] 
ok so let's focus on these two bugs this week

ryu [4:59 PM] 
set the channel topic: misc

ryu [4:59 PM] 
any other topic anyone wants to discuss?

ryu [5:01 PM]
ok thanks for the participation!  Have a good day!
NEW MESSAGES

yamamoto [5:02 PM] 
thank you
```