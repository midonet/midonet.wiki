## 2015-08-25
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