## 2015-07-28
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