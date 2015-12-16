## 2015-06-16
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