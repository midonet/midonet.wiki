## 2015-07-14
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