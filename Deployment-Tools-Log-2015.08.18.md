Meeting Agenda
--------------

Tuesday 18/8/2015 at 7:00 UTC (16:00 JST, 9:00 CEST, 00:00 PDT)

    Puppet Modules
    JuJu Ubuntu Reviews
    Fuel Plugin
    RDO Manager
    All-in-one Kilo + 2015.06
    Open Floor


Full logs
---------

```
devvesa [8:55 AM] 
Hi! It will be a deployment tools meeting in 5'

devvesa [9:00 AM] 
set the channel topic: Deployment Tools Meeting

devvesa [9:00 AM] 
Anyone here??

devvesa [9:10 AM] 
...

devvesa [9:13 AM]
Ok, let's cancel the meeting since nobody is here.

toni [9:13 AM] 
I'm here

devvesa [9:13 AM] 
last minute!

toni [9:13 AM] 
Sorry for the delay

yantarou [9:14 AM] 
i'm also here, but just "listening" in the background..

devvesa [9:14 AM] 
Ok, then let's wait 5 more minutes to see if anyone else joining

devvesa [9:14 AM]
Hi Jan :simple_smile:

yantarou [9:15 AM] 
Hi!

devvesa [9:21 AM] 
Ok, let's start

devvesa [9:22 AM]
Meeting agenda is here: https://github.com/midonet/midonet/wiki/Deployment-Tools-Meetings

GitHub
midonet/midonet
midonet - MidoNet is an Open Source network virtualization system for Openstack clouds

devvesa [9:22 AM]
First topic is *Puppet Modules*

devvesa [9:22 AM] 
set the channel topic: Deployment Tools Meeting - *Puppet Modules*

toni [9:22 AM] 
Was the faraway fix merged?

devvesa [9:23 AM] 
I do not know. Let me check it

toni [9:23 AM] 
Ok

devvesa [9:23 AM] 
No. It was not.

toni [9:23 AM] 
Ok

devvesa [9:23 AM] 
I think there were problems on Jenkins yesterday

toni [9:24 AM] 
Ah

devvesa [9:25 AM] 
Background for listeners: @alexander found a bug that didn't allow you to create host_registration nor gateway

devvesa [9:25 AM] 
because a dependency on Faraday. Puppet agent does evaluate the provider before run puppet code, so there was no way to install Faraday (Ruby library)

devvesa [9:26 AM]
which is the responsible to call midonet-api to register the host and define the gateway

devvesa [9:26 AM]
We have solved it, and we'll push a bugfix version of Puppet module 2015.06 (today, I hope)

devvesa [9:27 AM]
That's the patch that fixes the bug: https://review.gerrithub.io/#/c/243450/

toni [9:27 AM] 
we are also trying to get the rubygems-faraday package in epel

devvesa [9:27 AM] 
right

toni [9:27 AM] 
so we don't rely on gem for the installation

toni [9:28 AM]
ubuntu already has it packaged, fedora too

toni [9:28 AM]
so it shouldn't be too difficult to get it in

devvesa [9:28 AM] 
How does this work? Do we need to wait until a new RH/EPEL release?

devvesa [9:28 AM]
or they keep adding packages all the time on their repos?

toni [9:29 AM] 
no

toni [9:29 AM]
inclusion in the EPEL repos is async

toni [9:29 AM]
to Fedora as well

devvesa [9:29 AM] 
great

devvesa [9:30 AM]
Another thing: I have crossed some mails with Richard Raseley from Puppetlabs

toni [9:30 AM] 
about?

devvesa [9:30 AM] 
We'll take conversations again to get the module approved by puppetlabs

toni [9:31 AM] 
ok

devvesa [9:31 AM] 
I think the big TODO from next module version (2015.09?) is get it approved

devvesa [9:31 AM]
Since main functionality is already done

toni [9:31 AM] 
what does that entail?

devvesa [9:31 AM] 
get module approved?

devvesa [9:32 AM]
it does guarantee that the module has the quality to be installed in production

toni [9:33 AM] 
no

toni [9:33 AM]
what are the steps :wink:

devvesa [9:33 AM] 
oh, just follow their indications about code conventions and module organization

devvesa [9:34 AM]
for instance, we have to remove the hiera_data dependency and use the ugly and typical ::param class and so on

devvesa [9:34 AM]
and then, ask to get approved

devvesa [9:34 AM]
https://forge.puppetlabs.com/approved

toni [9:35 AM] 
@devvesa: we'll not leave hiera as an option?

devvesa [9:35 AM] 
yes: we have to open a ticket in `tickets.puppetlabs.com`

toni [9:35 AM] 
(I say it because Juju depends on it)

devvesa [9:36 AM] 
we shouldn't: Hiera is always an option on orchestration manifests, but module should not define any hiera data

devvesa [9:36 AM]
so on JuJu you'll need to define all the hiera params, instead of define only the ones you are overriding

devvesa [9:36 AM]
I much prefer our current approach, because it is easier to orchestrate, but these are their rules

toni [9:37 AM] 
all of them?!

toni [9:37 AM]
God, is that inconvenient...

devvesa [9:37 AM] 
we can define default values

devvesa [9:38 AM]
on the puppet class

devvesa [9:38 AM]
depending on the underlay OS

devvesa [9:38 AM]
there are options, don't worry :simple_smile:

devvesa [9:38 AM]
but when it comes to hiera, we have to remove it

toni [9:39 AM] 
:confused:

toni [9:39 AM]
if we have to, we have to

toni [9:39 AM]
I guess

devvesa [9:40 AM] 
ok, let's move on

devvesa [9:40 AM] 
set the channel topic: Deployment Tools Meeting - *JuJu Ubuntu Reviews*

devvesa [9:40 AM] 
You have the token @toni

toni [9:41 AM] 
Yesterday we made good progress with Juju

toni [9:41 AM]
I spotted some configuration issue with the official charms

toni [9:41 AM]
and the deployment of the subordinates for midonet_agent worked

toni [9:42 AM]
there is pending an issue with midonet_api deployment

toni [9:42 AM]
that for some reason puppet failed to deploy

toni [9:42 AM]
despite the hiera configuration looking ok

toni [9:42 AM]
it may have been an accidental issue retrieving the gpg key for the repo

toni [9:42 AM]
I'll re-deploy

toni [9:43 AM]
once that works, we have to test the cloud it deployed

devvesa [9:43 AM] 
what kind of fail?

toni [9:43 AM] 
and submit

toni [9:43 AM]
```2015-08-18 00:20:05 INFO host-relation-joined ^[[1;31mError: /Stage[main]/Main/Apt::Key[key]/Apt_key[key]/ensure: change from absent to present failed: Execution of '/usr/bin/apt-key adv --keyserver keyserver.ubuntu.com --recv-keys BC4E4E90DDA81C21396081CC67B38D3A054314CD' returned 2: Executing: gpg --ignore-time-conflict --no-options --no-default-keyring --homedir /tmp/tmp.uUB8Gpxllk --no-auto-check-trustdb --trust-model always --keyring /etc/apt/trusted.gpg --primary-keyring /etc/apt/trusted.gpg --keyserver keyserver.ubuntu.com --recv-keys BC4E4E90DDA81C21396081CC67B38D3A054314CD
2015-08-18 00:20:05 INFO host-relation-joined gpg: requesting key 054314CD from hkp server keyserver.ubuntu.com
2015-08-18 00:20:05 INFO host-relation-joined ?: keyserver.ubuntu.com: Connection refused
```

devvesa [9:44 AM] 
Oh, but that does not seem a puppet-midonet error, right? (edited)

toni [9:45 AM] 
```2015-08-17 22:56:23 INFO keystone-relation-changed The following NEW packages will be installed: 
2015-08-17 22:56:23 INFO keystone-relation-changed   midonet-api 
2015-08-17 22:56:23 INFO keystone-relation-changed 0 upgraded, 1 newly installed, 0 to remove and 9 not upgraded. 
2015-08-17 22:56:23 INFO keystone-relation-changed Need to get 67.3 MB of archives. 
2015-08-17 22:56:23 INFO keystone-relation-changed After this operation, 75.5 MB of additional disk space will be used. 
2015-08-17 22:56:23 INFO keystone-relation-changed WARNING: The following packages cannot be authenticated! 
2015-08-17 22:56:23 INFO keystone-relation-changed   midonet-api 
2015-08-17 22:56:23 INFO keystone-relation-changed E: There are problems and -y was used without --force-yes 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[mNotice: /Stage[main]/Midonet::Midonet_api::Run/File[/usr/share/midonet-api/WEB-INF/web.xml]: Dependency Package[midonet-api] has failures: true^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[1;31mWarning: /Stage[main]/Midonet::Midonet_api::Run/File[/usr/share/midonet-api/WEB-INF/web.xml]: Skipping because of failed dependencies^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[mNotice: /Stage[main]/Midonet::Midonet_api::Run/Tomcat::Instance[midonet-api]/Tomcat::Instance::Package[tomcat7]/Package[tomcat7]: Dependency Package[midonet-api] has failures: true^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[1;31mWarning: /Stage[main]/Midonet::Midonet_api::Run/Tomcat::Instance[midonet-api]/Tomcat::Instance::Package[tomcat7]/Package[tomcat7]: Skipping because of failed dependencies^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[mNotice: /Stage[main]/Midonet::Midonet_api::Run/Tomcat::Config::Server::Connector[HTTP/1.1]/Augeas[server-/var/lib/tomcat7-Catalina-connector-8080]: Dependency Package[midonet-api] has failures: true^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[1;31mWarning: /Stage[main]/Midonet::Midonet_api::Run/Tomcat::Config::Server::Connector[HTTP/1.1]/Augeas[server-/var/lib/tomcat7-Catalina-connector-8080]: Skipping because of failed dependencies^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[mNotice: /Stage[main]/Midonet::Midonet_api::Run/File[/etc/tomcat7/Catalina/localhost/midonet-api.xml]: Dependency Package[midonet-api] has failures: true^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[1;31mWarning: /Stage[main]/Midonet::Midonet_api::Run/File[/etc/tomcat7/Catalina/localhost/midonet-api.xml]: Skipping because of failed dependencies^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[mNotice: /Stage[main]/Midonet::Midonet_api::Run/Service[tomcat7]: Dependency Package[midonet-api] has failures: true^[[0m 
2015-08-17 22:56:23 INFO keystone-relation-changed ^[[1;31mWarning: /Stage[main]/Midonet::Midonet_api::Run/Service[tomcat7]: Skipping because of failed dependencies^[[0m ```

toni [9:45 AM]
that part I do with puppet's apt

toni [9:45 AM]
this part is done by the puppet-midonet

devvesa [9:46 AM] 
yes, but the error comes from the key problem

toni [9:47 AM] 
yup

toni [9:47 AM]
I'll try to just re-deploy

devvesa [9:48 AM] 
ok. let me know if you need help

devvesa [9:48 AM]
moving on?

devvesa [9:48 AM]
it late! :simple_smile:

toni [9:48 AM] 
sure

devvesa [9:48 AM] 
set the channel topic: Deployment Tools Meeting - *Fuel Plugin*

devvesa [9:49 AM] 
That one is easy

devvesa [9:49 AM]
It' s under review by Mirantis

toni [9:49 AM] 
waiting for an answer

devvesa [9:49 AM] 
yes.

toni [9:49 AM] 
and today Carmela should start work on the Fuel MEM plugin

devvesa [9:49 AM] 
should we discuss about MEM here?

toni [9:49 AM] 
since presumably the puppet-midonet-mem will be able to be published

toni [9:50 AM]
@devvesa: it's an open source Fuel plugin :wink:

devvesa [9:50 AM] 
ooook

toni [9:50 AM] 
but no deep discussion necessary

toni [9:50 AM]
there's not much to say for now

devvesa [9:50 AM] 
No, just waiting from Mirantis. The guy who has to test it said the documentation seems good enough

devvesa [9:51 AM]
Which is good

toni [9:51 AM] 
:wink:

devvesa [9:51 AM] 
I still don't have received any feedback from the Test Plan that @aojea gave to them

devvesa [9:51 AM]
nothing else

toni [9:52 AM] 
ok

devvesa [9:52 AM] 
set the channel topic: Deployment Tools Meeting - *RDO Manager*

toni [9:52 AM] 
did you take a look at the roles?

devvesa [9:52 AM] 
We start a new topic!

toni [9:52 AM] 
and the abuse possibilities?

devvesa [9:52 AM] 
I'm afraid we will need to collaborate upstream

toni [9:52 AM] 
no doubt about that

toni [9:53 AM]
it's a good thing though :wink:

toni [9:53 AM]
opportunities for making friends :wink:

devvesa [9:53 AM] 
Today I'll send a mail to `rdo-list` and tripleO

devvesa [9:53 AM]
Yes. But the deadline can be affected

toni [9:53 AM] 
the deadline is fixed

toni [9:53 AM]
by the repo freeze

toni [9:54 AM]
so we either make it

toni [9:54 AM]
or we don't (edited)

toni [9:54 AM]
the deadline stays :stuck_out_tongue: (edited)

devvesa [9:54 AM] 
Did the chance to read my beautiful trello card? https://trello.com/c/S5dyAP17/5-rdo-manager-development-plan

toni [9:54 AM] 
no, I'll look at it after the meeting

devvesa [9:55 AM] 
It's about the work that (right now) I think we have to do

devvesa [9:55 AM]
I couldn't find any vendor-specific code on TripleO and related projects

toni [9:55 AM] 
yes

toni [9:55 AM]
we'd probably be the first

devvesa [9:56 AM] 
that can be good or bad :simple_smile:

toni [9:56 AM] 
so we get to be guinea pigs

toni [9:56 AM]
ok, just read it

toni [9:56 AM]
let's send the email

toni [9:56 AM]
and try the irc channel in parallel

devvesa [9:56 AM] 
I'm on the channel already

toni [9:57 AM] 
good

toni [9:57 AM]
do you know whom to ask? (edited)

devvesa [9:57 AM] 
on TripleO, no. on RDO, yes

devvesa [9:58 AM]
But I feel like most of the RDO folks are more involved than ever in TripleO

devvesa [9:58 AM]
well, better said: TripleO is mostly run by RDO folks

devvesa [9:59 AM]
We'll figure out

devvesa [9:59 AM]
Anything to add?

devvesa [10:00 AM]
ok

toni [10:00 AM] 
nope

devvesa [10:00 AM] 
set the channel topic: Deployment Tools Meeting - *All-in-one Kilo + 2015.06*

devvesa [10:00 AM] 
@tomoe: are you available?

toni [10:01 AM] 
he's on a meeting

toni [10:01 AM]
(so am I)

toni [10:01 AM]
:stuck_out_tongue:

devvesa [10:01 AM] 
I've added this topic since you asked for it a couple of times on the Open Floor

devvesa [10:01 AM]
oh

toni [10:01 AM] 
oh

toni [10:01 AM]
here he is

tomoe [10:01 AM] 
yeah i am

tomoe [10:01 AM]
in a meeting

toni [10:01 AM] 
I can even hear him typing

tomoe [10:01 AM] 
will catch you guys later

devvesa [10:01 AM] 
Ok. I update the situation and you can read it later

devvesa [10:02 AM]
Puppet OpenStack modules for Kilo were released about a month ago

devvesa [10:02 AM]
But the orchestration project: puppetlabs-openstack is not up to date

devvesa [10:02 AM]
I asked to puppetlabs people where to do and what was the release date for that

toni [10:02 AM] 
and from what we know there's not going to be

devvesa [10:02 AM] 
yup

toni [10:03 AM] 
so we could check if the RH ones also work for Ubuntu

toni [10:03 AM]
if it is the case

toni [10:03 AM]
use that

toni [10:03 AM]
otherwise

devvesa [10:03 AM] 
so I asked to them what they plan to use

toni [10:03 AM] 
we go the puppet way

devvesa [10:03 AM] 
is Ubuntu a requirement?

toni [10:03 AM] 
of defining every module separately (which I guess it's what the puppet people do)

toni [10:03 AM]
I guess it is not a hard one

devvesa [10:04 AM] 
I start to think that TripleO is the way to go

devvesa [10:04 AM]
They have an script called `instack.sh` that builds the undercloud

devvesa [10:04 AM]
in a single machine

devvesa [10:05 AM]
then you can use this undercloud to deploy midonet

toni [10:05 AM] 
yes, with all the puppet expertise RH has (foreman)

toni [10:05 AM]
there must be good reason they moved to that model

toni [10:06 AM]
however, that seems a bit cumbersome for our all-in-one needs

devvesa [10:06 AM] 
it depends

devvesa [10:06 AM]
if we keep a machine that's the undercloud

devvesa [10:06 AM]
we can deploy any all-in-one overcloud anywhere

devvesa [10:06 AM]
from that machine

toni [10:07 AM] 
yes

toni [10:07 AM]
I guess I still have to get used to a heavy deployer machine

toni [10:07 AM]
tbf, I want our future allinone to be based on Kolla (edited)

devvesa [10:08 AM] 
that would be good too, problem is always the same: lack of collaborators

devvesa [10:08 AM]
oh, I got the first Fuel review now :simple_smile:

toni [10:08 AM] 
the Kolla community would welcome us

devvesa [10:08 AM] 
https://bugs.launchpad.net/fuel-plugins/+bug/1485886
Fuel ISO# MirantisOpenStack-6.1 Description: Error running RPC method granular_deploy: Failed to execute hook 'midonet-fuel-plugin-2.0.0' Puppet run failed. Enviroment: OS: CentOS 6.5 Compute: QEMU Networking Setup: Neutron with GRE segmentation Ceph storage: No Additional services: all by default Steps to reproduce: 1. Install midonet plugin 2. Create new env 3. Enable midonet plugin 4. Deploy env with calico and following nodes: Controller Compute, cinder ...

toni [10:08 AM] 
it's more of a lack of time on our side

toni [10:09 AM]
`Deployment is failed` ?

toni [10:09 AM]
I love slavic English :simple_smile:

devvesa [10:10 AM] 
haha

devvesa [10:10 AM]
well, 10 minutes out of time. time to leave it?

devvesa [10:12 AM]
let's finish the meeting

devvesa [10:12 AM]
Thanks @toni!
```