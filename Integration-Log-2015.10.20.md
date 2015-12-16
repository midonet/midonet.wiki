## 2015-10-20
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