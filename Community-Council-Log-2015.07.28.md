```
Sandro Mathys [18:00] 
Alright, meeting time :simple_smile: Who's here?

Sandro Mathys [18:00]
Agenda is at https://github.com/midonet/midonet/wiki/Community-Council-Agenda-2015.07.28

GitHub
midonet/midonet
midonet - MidoNet is an Open Source network virtualization system for Openstack clouds

Sandro Mathys [18:00]
@here hello everyone :simple_smile:

aojeam [18:02] 
hi

Sandro Mathys [18:03] 
yay, at least someone :smile:

Carmela Rubiños [18:03] 
hi!

lucas [18:04] 
hello

Ivan Kelly [18:04] 
hi

Sandro Mathys [18:05] 
Hello everyone :simple_smile:

Sandro Mathys [18:05]
Hoping @devvesa is also going to show up as he owns half of today's agenda :wink:

lucas [18:06] 
he’s arriving

Jaume Devesa [18:07] 
hi!

Jaume Devesa [18:07]
o/

Jaume Devesa [18:07]
sorry I am late

Jaume Devesa [18:07]
I am a coffee addict

Sandro Mathys [18:07] 
I was hoping for some folks from outside Europe as well...but well, let's get started :wink:

Sandro Mathys [18:07]
I'll keep the action items review short.

guillermo [18:07] 
hello

Sandro Mathys [18:08] 
We migrated the wiki to https://github.com/midonet/midonet/wiki and http://wiki.midonet.org does now redirect people there

slackbot [18:08] Only you can see this message
Pssst! I didn’t unfurl https://github.com/midonet/midonet/wiki because it was already shared in this channel quite recently (within the last hour) and I didn’t want to clutter things up.

Sandro Mathys [18:08] 
The redirect is also page-aware, i.e. specific links get redirected to the right place, too :simple_smile:

Sandro Mathys [18:08]
Still, wiki.midonet.org might go away, so links should be updated.

Sandro Mathys [18:09]
I documented the lazy consensus decision making rule, but will make that part of a separate agenda item

Sandro Mathys [18:09]
And, I've finally set up askbot - Ask MidoNet can now be found at https://ask.midonet.org/
Questions and answers about MidoNet

Sandro Mathys [18:10]
We're not yet promoting it outside of the core community because we'd like to seed it first.

Sandro Mathys [18:10]
Everyone is welcome to add a few Qs and give some As :wink:

Sandro Mathys [18:10]
Also, let me know if there's any issues or something is unclear about it :simple_smile:

Sandro Mathys [18:11]
@jf blogged about the 2015.06/.1 release(s) here, feel free to share the link: http://blog.midonet.org/midonet-2015-06-release/
The MidoNet Blog
MidoNet 2015.06 release - The MidoNet Blog
The MidoNet project is pleased to announce the release of MidoNet 2015.06. (78KB)
July 16th at 22:44


Jaume Devesa [18:11] 
Is there any policy to establish whether we should put Q on ask or in mailing list?

Sandro Mathys [18:11] 
...and he's probably also going to give a talk about it at an online meetup that we're about to schedule :simple_smile:

Sandro Mathys [18:12]
@devvesa: no, whatever you like better :simple_smile:

guillermo [18:12] 
i'd encourage people to post Q's to the mailing list

guillermo [18:12]
then feed documentation

Sandro Mathys [18:12] 
trying to lower the barrier for (new) users - whatever suits them best

guillermo [18:12] 
unless we want a dead mailing list

Galo [18:12] 
hi, sorry I?m late too

guillermo [18:12] 
in which case we can just call it, 'list'

Sandro Mathys [18:12] 
well, if users don't like mailing lists, we should not force them there, I think

Sandro Mathys [18:13]
So far, we've only had mailing lists and the user list is pretty much dead - so hoping Ask will a bit more action

Jaume Devesa [18:13] 
maybe a good compromise would be to speak about new functionalities on mailing list and 'support' questions for already released features on ask

Jaume Devesa [18:14]
don't take it seriously, just a quick idea right now

Sandro Mathys [18:15] 
Well, we decided in an earlier meeting that we'll set up an askbot and we've had a (broken) link to Stack Overflow all the time - so we'll go with it for now. If it needs any policies, please schedule them for a meeting and we'll discuss it :simple_smile:

guillermo [18:15] 
ML gets pushed to people, people have to go to ask explicitly, with the amount of participation we have, splitting activity on two channels is bad IMHO

guillermo [18:15]
i'm not against ask

Jaume Devesa [18:15] 
this was my point when we talked about it, @guillermo

guillermo [18:15] 
i'm against bypassing the mailing list

Sandro Mathys [18:16] 
people also need to subscribe the list first - which not too many have done :simple_smile: People can ask questions on Ask without registering :simple_smile:

guillermo [18:16] 
anyway, my 2c

Sandro Mathys [18:16] 
But as I said, we need to schedule this for another time if we need some policies or such :simple_smile:

Jaume Devesa [18:16] 
but by consensus we agreed is better to have two channels and let the people choose

guillermo [18:16] 
again, i'm not against Ask, I'd encourage *current* project participants to go to the ML first

guillermo [18:17]
and then feed Ask

Sandro Mathys [18:17] 
we can always encourage that, of course :simple_smile:

Sandro Mathys [18:17]
that's been it from the action items - @devvesa there's two agenda items from you, which one do you want to deal with first? :wink:

Jaume Devesa [18:19] 
up to you

Sandro Mathys [18:19] 
Well, let's start with `Moving to IRC` then :simple_smile:

Jaume Devesa [18:19] 
+1000, move on

Jaume Devesa [18:19]
:smile:

Jaume Devesa [18:21]
Seriously: I am absolutely for moving to IRC: more devs are used to use it, plugins for logging, more community-focused

Jaume Devesa [18:21]
what the rest of the people here think about it?

Carmela Rubiños [18:21] 
I totally agree

Galo [18:21] 
+1

Sandro Mathys [18:22] 
I agree, particularly the more we try to cooperate with other communities - like RDO, OPNFV, etc.

Sandro Mathys [18:22]
And I assume it already is wrt existing communities we're related to, like OpenStack/Neutron

Sandro Mathys [18:23]
Concerns of course, are users who might not be familiar with IRC - and Slack is probably more intuitive to them

Sandro Mathys [18:23]
But most (prospective) users also interact with those other communities, so they probably know IRC already.

Sandro Mathys [18:23]
And there's good web clients for IRC nowadays

Carmela Rubiños [18:23] 
I think most of the IT people are used to IRC, I actually don’t know anyone who never used IRC (mostly freenode) for technical purposes

Sandro Mathys [18:24] 
e.g. this: https://kiwiirc.com/client/irc.freenode.net:+/midonet/?nick=guest? (we could even add a widget on our website for that)

Sandro Mathys [18:25]
@carmela: that's only true for OSS enthusiasts, I'd say. I know e.g. a lot of VMware operators who have no idea about IRC

Carmela Rubiños [18:25] 
yeah, that would facilitate the things for anyone that does not want to install an IRC client

Galo [18:27] 
this depends on the audience

Sandro Mathys [18:27] 
So, it looks like everyone present agrees - but as @galo suggested before the meeting, we should probably also give people a chance to weigh in asynchronously.

Galo [18:27] 
if what we want is developers to join, we should use IRC

Galo [18:27]
if we want users, probably other systems are better as people is not used to join IRC

Galo [18:27]
they are two separate audiences and I think it's a mistake to conflate both

Duarte Nunes [18:28] 
slack is gaining traction (e.g., https://dist-sys-slack.herokuapp.com/)

Jaume Devesa [18:28] 
users can be encouraged to use ask or mailing lists right?

Carmela Rubiños [18:28] 
with solutions like kiwiirc.com you don’t need to know how IRC works, it’s really similar to slack.com but without need to register. I mean, for the final user it doesn’t matter which protocol is behind the client

Carmela Rubiños [18:29]
and on the other hand, it’s what galo said, more developers would join if we are on freenode

Toni Segura [18:29] 
I'm probably late but..

Toni Segura [18:29]
+1 for irc

Sandro Mathys [18:30] 
I think, there's two kinds of users: 1) enthusiasts who already interact with other projects (over mailing lists or IRC) and 2) people who pay for enterprise services and they will neither join IRC nor Slack :wink:

Sandro Mathys [18:31]
Or are there really users who don't use mailing lists or IRC and are still interacting with other projects? If so, how?

Sandro Mathys [18:31]
Most projects I know provide mailing lists and IRC channels, some also Ask or a forum - and except for the forum, we provide all of that as well :simple_smile:

Toni Segura [18:32] 
I wouldn't overthink this... Developers want IRC, we move development and integration discussions to irc

Toni Segura [18:33]
For my team (integrations and installers) it is much easier to get people of the other side to join our channel and collaborate

Carmela Rubiños [18:33] 
but I think the point is (in the option 1) to use slack or IRC or another solution, but not all of them; and moreover to have a mailing list for “other kind” of users

Sandro Mathys [18:34] 
well, I'd rather not have both @toni :simple_smile:

Toni Segura [18:34] 
I answered to many times the: `What's your IRC channel, I'll come to discuss` with `Well... You see... We use something called slack`

Sandro Mathys [18:35] 
agreed, not being on IRC is a major hurdle for interaction with other projects

Sandro Mathys [18:35]
@devvesa: could you write a summary of what's been said and also invite the mailing list to the discussion? Just so we've covered both, sync and async communication channels. Or should I do it? :wink:

Sandro Mathys [18:36]
Or someone else :simple_smile:

Toni Segura [18:36] 
@red: I can't talk for general nor operators, but:
-containers,
- fuel
- juju-charms
I can say that they would be easily on IRC

Toni Segura [18:36]
also for developers for my part

yamamoto [18:36] 
is slack irc gateway usable?

Toni Segura [18:36] 
but there are much bigger users

Sandro Mathys [18:36] 
+rdo, +opnfv, ... the list is very long :wink:

Toni Segura [18:36] 
so I defer to them

Jaume Devesa [18:36] 
@red: :+1:

Toni Segura [18:36] 
@yamamoto: I would rather not go that path

Toni Segura [18:37]
it is not convenient

Toni Segura [18:37]
it's too one-sided

Sandro Mathys [18:38] 
agreed

Sandro Mathys [18:38]
@devvesa: alright, thanks :simple_smile:

Sandro Mathys [18:39]
next topic than, is `Log the meetings. Doing manually is a pain in the ass` @devvesa

Toni Segura [18:39] 
on irc we can just put the meetbot

Jaume Devesa [18:39] 
well, we can discuss that one once the Slack vs IRC is decided

Toni Segura [18:39] 
like everybody else does...

Jaume Devesa [18:39] 
but I am with toni: with IRC is far easier

Jaume Devesa [18:39]
and well tested

Sandro Mathys [18:39] 
okay, thought so @devvesa :simple_smile:

Sandro Mathys [18:39]
@toni yes, indeed, meetbot :heart:

Sandro Mathys [18:40]
btw, since we used IRC before moving to Slack - do we have a proper bot set up already?

Sandro Mathys [18:40]
(that's still running or could just be enabled again?)

Toni Segura [18:40] 
there used to be one

Toni Segura [18:41]
I can't recall

Sandro Mathys [18:41] 
okay, I can set up a supybot with meetup plugin then :simple_smile:

Toni Segura [18:41] 
it's not there anymore

Sandro Mathys [18:41] 
so we'll postpone the logging discussion to see whether it becomes obsolete :simple_smile:

Sandro Mathys [18:42]
next are Online Meetups, which live here: http://www.meetup.com/Online-MidoNet-Meetup/

Meetup
Online MidoNet Network Virtualization Meetup
This is the home of all online meetups related to network virtualization, with a focus on MidoNet, the open source network virtualization platform. We'll cover topics related to development, operation

Sandro Mathys [18:42]
There's only been one so far, but we want to have them more regularly in future

Sandro Mathys [18:42]
So please spread the word about that meetup group :simple_smile:

Sandro Mathys [18:43]
Also, we currently are looking into @jf and @toni giving two separate presentations - but we'll need more people presenting later on, so please do let me know if you have anything to present :simple_smile:

Sandro Mathys [18:43]
the form is completely free - 20 minutes are as good as 50 minutes, slides as good as a demo, ...

Toni Segura [18:44] 
I'm sure @devvesa will want to do one about fuel deployment

Toni Segura [18:44]
:simple_smile:

Sandro Mathys [18:44] 
(if no-one speaks up, we'll just let @toni give a presentation once a month :wink: ) (edited)

Jaume Devesa [18:44] 
Why everybody assumes that I am eager to work?

Jaume Devesa [18:44]
:smile:

Toni Segura [18:44] 
@devvesa: because we know you :stuck_out_tongue:

Sandro Mathys [18:45] 
oh, of course, all levels and different target groups are welcome as well :simple_smile:

Sandro Mathys [18:46]
so yea, let me know if you'd like to present at some point :smile:

Sandro Mathys [18:46]
Last topic for today - I set up a Governance wiki page: https://github.com/midonet/midonet/wiki/Governance

slackbot [18:46] Only you can see this message
Pssst! I didn’t unfurl https://github.com/midonet/midonet/wiki/Governance because it was already shared in this channel quite recently (within the last hour) and I didn’t want to clutter things up.

Sandro Mathys [18:47] 
It's a draft right now, but there's hopefully nothing new on it - just things, that might have been unclear for newcomers so far.

Sandro Mathys [18:47]
Plus, it's where I documented the lazy consensus rule from the last meeting

Sandro Mathys [18:48]
so, as you can see, it's basically just stating that we don't have formal (elected or appointed) governance bodies but free-for-all meetings instead. And that there's basically the group that mostly cares about development and the group that cares about the rest :wink:

Sandro Mathys [18:49]
Any input on that? Otherwise, I'd like to see some votes on whether this draft can be accepted :simple_smile:

Jaume Devesa [18:49] 
Nothing to say, @red

Sandro Mathys [18:50] 
anyone -1?

Carmela Rubiños [18:50] 
(me neither)

Sandro Mathys [18:50] 
Well, I count that as accepted then, if there's no disagreement :simple_smile:

Sandro Mathys [18:51]
and I think that's been all on the agenda so let's open the floor - anyone got anything to discuss?

Sandro Mathys [18:52]
if you haven't yet, don't forget to vote for openstack summit tokyo sessions :wink:

Sandro Mathys [18:54]
I tried to get people to tell me if they're talking about OSS MidoNet, but didn't get much replies - so the best link I have is the one from Midokura which includes all OSS MidoNet as well as MEM sessions: http://blog.midokura.com/2015/07/voting-now-open-openstack-summit-tokyo/
Midokura Blog
Voting is now open for the OpenStack Summit in Tokyo! - Midokura Blog
こんにちは Hurry, polls close on Thursday, July 30 at 11:59pm PDT Midokura and our customers and partners huddled together and submitted a few topics into the summit that we think you’ll find interesting. We’ve gone hog wild, our line-up ranges from ecosystem topics like cloud security with Intel, cloud funding with INCJ, NTT Docomo Ventures … Read More ...
July 24th at 18:00

Sandro Mathys [18:54]
I think only a few of them are MEM-specific or target an enterprise audience, anyway :wink:

Sandro Mathys [18:55]
Alright, if no-one else has anything to discuss...we'll adjourn the meeting here so @devvesa can go write that email :wink:

Jaume Devesa [18:55] 
haha

Jaume Devesa [18:55]
ok

Toni Segura [18:56] 
@red: you didn't ask me, but my presos are OSS specific

Toni Segura [18:56]
maybe it was self-evident, on second thought :stuck_out_tongue:

Sandro Mathys [18:56] 
well, Midokura people were repeatedly @ channel'd in the Midokura Slack :wink:

Sandro Mathys [18:57]
Alright, meeting adjourned :simple_smile: Thanks everyone!

Jaume Devesa [18:57] 
thanks!

Carmela Rubiños [18:57] 
thanks @red

Toni Segura [18:58] 
thanks for the meeting!
```