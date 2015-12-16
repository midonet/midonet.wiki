## 2015-10-06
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