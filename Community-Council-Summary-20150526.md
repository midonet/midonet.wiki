```
Toni Segura [01:00] 
is here

Sandro Mathys [01:00] 
Alright @channel, it's time for our 2nd community council meeting. Let's start with the roll call: 

who's here? :simple_smile:

Sandro Mathys [01:01]
Damn you @toni, don't always be so impatient :stuck_out_tongue:

Toni Segura [01:01] 
:wink:

Jorju [01:01] 
is here

Ivan Kelly [01:02] 
is here

Galo [01:02] 
is here

Sandro Mathys [01:02] 
Good to see some new faces, that weren't here last time :simple_smile:

JF [01:03] 
hi everyone

Tim Fall [01:03] 
is not here

Sandro Mathys [01:03] 
Alright, hello everyone - late joiners care still welcome to stay hi :simple_smile: Let's start with 

the agenda: http://wiki.midonet.org/CommunityCouncil/Meetings/2015-05-26

Sandro Mathys [01:04]
First, let's quickly follow up on the action items from last week: 

http://wiki.midonet.org/CommunityCouncil/Meetings/2015-05-12/Summary#Action_Items

Sandro Mathys [01:05]
First point is a small requested addition to the meeting guidelines, and I took the chance to also 

improve it a tiny bit: http://wiki.midonet.org/MeetingGuidelines?action=diff&rev1=1&rev2=2

Sandro Mathys [01:06]
The guidelines were basically accepted already, so this is only about the change. Any comments? 

Otherwise, let's hear your votes :simple_smile:

Sandro Mathys [01:07]
Everyone is invited to speak up or cast a vote, by the way :simple_smile:

Toni Segura [01:07] 
+1

Toni Segura [01:07] 
likes the edits

Toni Segura [01:09] 
@channel: let's see the votes. Don't keep the cards so close to the chests

Jorju [01:09] 
+1

Sandro Mathys [01:10] 
Well, abstaining is fair enough and I figure people have had time to bring up objections, so this 

should be good :simple_smile:

Jaume Devesa [01:10] 
is here arriving late

Sandro Mathys [01:11] 
The other actions items - I've started the CodeOfConduct discussion, but would like to see some more 

opinions before we bring it back to the meeting.

Sandro Mathys [01:11]
And I didn't have time to draw up blog guidelines due to OpenStack Summit and such, so I'll re-add 

that to today's action items as well.

Sandro Mathys [01:12]
Planet MidoNet has been operational for a while, but needs a proper theme - and be put into a git 

repo, and be integrated with gerrit. So still on the todo list as well.

Jaume Devesa [01:12] 
Can we see a preview?

Jaume Devesa [01:12]
:simple_smile:

Sandro Mathys [01:13] 
Sure, this is one of the included themes: http://planet.midonet.org/

Sandro Mathys [01:13]
And only MidoNet Blog is aggregated right now.

Jaume Devesa [01:13] 
I love this GNU-style

Sandro Mathys [01:14] 
This is with OpenStack's theme, minus the header and footers - but that one is probably protected, 

so we need to do our own :simple_smile: http://ostplanet.midonet.org/

Jaume Devesa [01:14] 
Richard Stallman would download our blog with his mail daemon happily

Sandro Mathys [01:15] 
well, for that, there's an RSS feed :stuck_out_tongue:

Sandro Mathys [01:15]
Jaume, you've started the quickstart discussion on the mailing list, what's the status there?

Jaume Devesa [01:15] 
It seems like most people agrees on puppet all-in-one solution. Although it has not been an official 

vote

Jaume Devesa [01:16]
I received also feedback that current documentation: http://wiki.midonet.org/OpenStack%20Puppet

Jaume Devesa [01:16]
is too much vagrant focused. It should be modified

Toni Segura [01:16] 
+1 to that

Sandro Mathys [01:16] 
+1 as well :simple_smile:

Jaume Devesa [01:17] 
Can we officially say that quickstart will be puppet all-in-one?

JF [01:17] 
+1

Jaume Devesa [01:17] 
+1

Sandro Mathys [01:17] 
people should be able to learn how to deploy it for production usage :simple_smile:

Sandro Mathys [01:18]
+1 to puppet all-in-one quickstart

Jorju [01:18] 
+1 to puppet -1 to vagrant

Sandro Mathys [01:18] 
For those who don't know, we're referring to the Quickstart section on our homepage: 

http://www.midonet.org/

Sandro Mathys [01:19]
It's currently featuring MidoStack, which is deprecated and probably not ideal for other reasons

Jaume Devesa [01:19] 
not ideal for anything, i would say

Toni Segura [01:20] 
some people like tough love

Sandro Mathys [01:20] 
So, since everyone seems in agreement, can you keep working on this @devvesa?

Jaume Devesa [01:20] 
I'll do

Jaume Devesa [01:20]
I'll sent a mail to mailing list once finished

Sandro Mathys [01:20] 
Great, thanks :simple_smile:

Jaume Devesa [01:21] 
although I will need @adjohn  for the web

Toni Segura [01:21] 
devvesa

Toni Segura [01:21]
I have access to web editing

Sandro Mathys [01:21] 
I should be able to put the changes online as well :simple_smile:

Toni Segura [01:21] 
if @adjohn is okay with it I can help with that

Toni Segura [01:21]
oh, better @red then :stuck_out_tongue:

Sandro Mathys [01:22] 
Just put on the mailing list what needs to be changed, and I'm sure one of us will pick it up 

:simple_smile:

Toni Segura [01:22] 
I thought it could be done with a pull request to the webpage repo

Toni Segura [01:22]
@adjohn: is that one public?

Sandro Mathys [01:22] 
if it isn't, we should work on that too :simple_smile:

Sandro Mathys [01:23]
I'll check that later

Toni Segura [01:23] 
thanks

Sandro Mathys [01:23] 
Alright, next topic. Since @adjohn doesn't seem present, we'll skip his point and jump to @toni's 

"Upstream release status monitoring in council meetings"

Sandro Mathys [01:23]
what's the question / proposal here, @toni? :simple_smile:

Toni Segura [01:24] 
well, I sent a _summary_ over email last night

JF [01:24] 
it’s on the "MidoNet release cycle” thread

Toni Segura [01:24] 
basically it is about having release management upstream

Toni Segura [01:24]
keeping the last 15 or 20 minutes of this meeting

Toni Segura [01:24]
for a roll call of team representatives

Toni Segura [01:25]
that will update on the state of the features for the upcoming release

Toni Segura [01:25]
and were "release go" "release no go" will be pronounced

Toni Segura [01:25]
if delaying is necessary

Toni Segura [01:25]
please, if you haven't yet

Toni Segura [01:25]
read the email

Toni Segura [01:25]
and ask any questions you have

Toni Segura [01:26]
(also attempts to define the boundaries of when features can be proposed in the cycle and feature 

freeze)

Sandro Mathys [01:26] 
First of all, please avoid hijacking mail threads - open a new one for a new topic :simple_smile:

JF [01:27] 
there are several items on the proposal, I’m definitely +1 on sharing the updates if others feel 

it’s useful as well

Sandro Mathys [01:27] 
to be honest, I think this should go into a developer's meeting - it's not really connected to the 

community efforts we're dealing with here

Toni Segura [01:27] 
@red: I'll do that in the future (edited)

Toni Segura [01:28]
well, so then I propose to hold it 20min before the current meeting

JF [01:28] 
20mn before is challenging time for me :simple_smile:

Sandro Mathys [01:29] 
Developers have not yet seen a need for meetings yet, I suggested it more than once - but figure I 

should just go forward and schedule it :stuck_out_tongue:

Toni Segura [01:29] 
@red: it is necessary if we are to have visibility of the things we are working on

Sandro Mathys [01:29] 
Now at least I have a good reason to have a weekly developers meeting, I guess :wink:

Toni Segura [01:29] 
how they are evolving

Galo [01:29] 
give us a practical need and we'll flock to it

Galo [01:29]
I think weekly by default is too heavy

Galo [01:29]
we should only do meetings when necessary

Toni Segura [01:30] 
@galo: participation can be as simple as

Sandro Mathys [01:30] 
Well, they can be cancelled if the agenda is empty :simple_smile:

JF [01:30] 
bi-weekly ?

Toni Segura [01:30] 
`there's 10 proposed features in the etherpad and they are still undergoing review`

Galo [01:30] 
if it has a pre-circulated agenda it seems ok to me

JF [01:31] 
@toni: what etherpad?

Toni Segura [01:31] 
or `feature A spec has been merged, others still waiting`

Toni Segura [01:31]
@jf: that was just some example :wink:

JF [01:31] 
:simple_smile:

Toni Segura [01:31] 
I guess we'd keep a wiki like for the council meeting points

Galo [01:32] 
that seems very OSt-focused, so it actually sounds more of an OSt holon status/plannig meeting

Toni Segura [01:32] 
that points to the accepted specs

Toni Segura [01:32]
and the proposed ones

Galo [01:32] 
rather than developer wide

Toni Segura [01:32] 
actually no

Toni Segura [01:32]
this is for the whole, as I see it

Sandro Mathys [01:32] 
Alright, I'll kick off scheduling of a developers meeting then. :simple_smile:

Toni Segura [01:32] 
as a member of the community I'd love to see what the other teams are working on

Galo [01:32] 
that's why god invented JIRa boards

Galo [01:32]
:simple_smile: (edited)

Sandro Mathys [01:33] 
Purpose and such will be defined by the people attending, and the chair, I think - much like here 

:simple_smile:

Toni Segura [01:33] 
@galo: don't confuse God and the Devil

Toni Segura [01:33]
:wink:

Galo [01:33] 
well I mean, team status is visible, no need to duplicate it

Sandro Mathys [01:33] 
let's move on here, feel free to take this topic into #developers if you must :stuck_out_tongue:

Galo [01:33] 
but anyway yeah

Toni Segura [01:33] 
we can continue on the mailing list :wink:

Sandro Mathys [01:34] 
@jf, you're up next: "Simplify priority levels from 5 to 3"

JF [01:34] 
so, we have 5 level of priorities in the Jira issues now, that’s confusing

JF [01:34]
depending on who you talk to they have different interpretations

JF [01:35]
I’m suggesting to just keep 3 : critical, major, minor

JF [01:35]
This is mainly for managing bugs (edited)

Sandro Mathys [01:35] 
they always have different interpretations, even if you only have two :wink:

Toni Segura [01:35] 
+1

JF [01:35] 
true

Galo [01:35] 
the confusion is because we mix severity and priority

JF [01:36] 
here’s the proposal for documenting in wiki:

Galo [01:36] 
I'm ok with three, but people should understand that they are not meant to designate severity

Sandro Mathys [01:36] 
But critical, major and minor make sense, +1

JF [01:36] 
Critical : require immediate attention 
Major : requires urgent attention (as soon as possible)
Minor : best effort

JF [01:37]
anyone opposed to the change?

Galo [01:37] 
fine for me

JF [01:37] 
if not , I’ll update the existing issues to match those

Jorju [01:38] 
+1

JF [01:38] 
the issues of type blocker will move to critical (edited)

Toni Segura [01:38] 
I think blocker is special though

Toni Segura [01:38]
as in, it prevents the release

Toni Segura [01:38]
or any critical will?

JF [01:38] 
yes

Toni Segura [01:38] 
alright then

JF [01:39] 
I wouldn’t release something with a critical bug :simple_smile:

Galo [01:39] 
depends on the severity

Galo [01:39]
:

Toni Segura [01:39] 
I wouldn't say as much

Galo [01:39] 
:simple_smile:

Sandro Mathys [01:39] 
Do we have actual release criteria / guidelines, though? :simple_smile:

Toni Segura [01:39] 
I would release if it's not a new bug of this release

Toni Segura [01:40]
i.e. it's not a regression or a new bug

Toni Segura [01:40]
@red: I'm not aware that we do

JF [01:40] 
@red: good discussion , maybe separate, there are talks to form a QA group but nothing acted ...

Sandro Mathys [01:41] 
Sounds good

Sandro Mathys [01:41]
Not sure where these talks happen since I watch the mailing lists and slack channels, and haven't 

seen any, though :stuck_out_tongue:

Toni Segura [01:41] 
@jf: could you start an ml thread about the release guidelines?

JF [01:41] 
absolutely!

Toni Segura [01:42] 
thanks!

Sandro Mathys [01:43] 
Alright, so I think there is an agreement regarding the 5->3 change and everything else will be 

handled outside of this meeting :simple_smile:

Toni Segura [01:43] 
good

JF [01:43] 
great news

JF [01:44]
I will send a notification on the ML as well

Sandro Mathys [01:44] 
alright, thanks

Sandro Mathys [01:44]
@jf, you brought the release schedule discussion to the mailing list, do you feel this needs some 

more time or do you want to bring this up here now?

JF [01:45] 
no, I have a couple of technical question on the release dates but maybe it’s not the right moment

Toni Segura [01:45] 
how many topics do we still have to cover?

Sandro Mathys [01:46] 
alright, we'll postpone that to next week then :simple_smile:

Sandro Mathys [01:46]
2 left on the agenda @toni

Toni Segura [01:46] 
ok

Toni Segura [01:46]
so then @jf: ml or next meeting :wink:

JF [01:46] 
@toni and those interested, let’s discuss the release schedule on #developers after this

Toni Segura [01:47] 
ok, that can also work

Sandro Mathys [01:47] 
however, before we move on - as I'd like to finish on time today - is there any need for open floor 

discussions? If so, let's do that now - otherwise, we'll handle one more topic I guess

Toni Segura [01:47] 
and we ratify it next week

Toni Segura [01:47]
well, I'd like to propose the creation of a wiki page that links to low hanging fruit

Toni Segura [01:47]
that people that look for low priority non-urgent things to fix, contribute

Galo [01:47] 
I'd prefer not to

Toni Segura [01:47] 
can use

Galo [01:47] 
and instead label in JIRA

JF [01:48] 
there is a Jira for it already,

Galo [01:48] 
keeping 2 lists is unnecessary overhead

Galo [01:48]
ok so let's link to it

JF [01:48] 
and a link from wiki to Jira

JF [01:48]
in the how to contribute page

Toni Segura [01:48] 
yes, please

Toni Segura [01:48]
a link

Galo [01:48] 
:ok_hand:

JF [01:48] 
checking

Sandro Mathys [01:48] 
https://midonet.atlassian.net/issues/?jql=labels%3Dlow-hanging-fruit

Sandro Mathys [01:48]
linked from http://wiki.midonet.org/How%20to%20contribute

Sandro Mathys [01:49]
looks good to me :simple_smile:

JF [01:49] 
+1

Toni Segura [01:49] 
+1

Sandro Mathys [01:49] 
or did you have something else / more in mind, @toni?

Sandro Mathys [01:49]
alright, that's good then :simple_smile:

Sandro Mathys [01:50]
Just remind the developers to tag bugs, maybe :simple_smile:

Toni Segura [01:50] 
ok

JF [01:51] 
ok I’ll add to the mail on jira priorities, or you want to send something separately? (edited)

Sandro Mathys [01:51] 
Other open floor discussions?

Toni Segura [01:51] 
@jf: separate email

Toni Segura [01:51]
for visibility

JF [01:51] 
I send it or @red you take that action?

Sandro Mathys [01:52] 
+1, more smaller mails are generally better :simple_smile:

Sandro Mathys [01:52]
@jf I'd appreciate if you or any other developer would. Trying to focus on the parts that don't work 

as well as development does, myself :simple_smile:

JF [01:53] 
ok!

Sandro Mathys [01:55] 
Alright, last agenda item for today: how to track work items, initiatives and meeting action items, 

i.e. community rather than development related things. I figure Jira should work good for that, 

maybe with a new "community" project  in it. Or what do people think? Not familiar with MidoNet's 

Jira at all yet :simple_smile:

Toni Segura [01:56] 
well, the Jira for midonet is already community

Sandro Mathys [01:56] 
Or are non-development things already tracked, too? :simple_smile:

Toni Segura [01:56] 
we should just keep in mind to write to the ML about it

Sandro Mathys [01:56] 
sure, but I mean "community architecture", "community building", ...

Toni Segura [01:56] 
because not everybody is following such things

Sandro Mathys [01:57] 
AFAICS, all projects in the MidoNet Jira are about development or documentation so far 

:simple_smile:

Galo [01:57] 
personally, I'd start with a very light process (e.g., "send an email to the mailing list with your 

proposal")

Sandro Mathys [01:59] 
That's what we do right now I guess, use mailing list and wikis. But not sure how well this scales, 

particularly for things that take a bit longer and involve more people.

JF [01:59] 
@red: if you want to experiment with a Jira board, I can help you, then we can propose to everyone 

to join if we like the experiment

Galo [01:59] 
let's scale when it needs to scale

Sandro Mathys [01:59] 
Currently works for me, though :simple_smile:

Galo [01:59] 
is my view

Sandro Mathys [02:00] 
Alright, everyone okay with leaving it as is for the time being?

Sandro Mathys [02:00]
Appreciate the offer @jf, I'll come back to you once necessary :simple_smile:

JF [02:01] 
:simple_smile: ok!

Toni Segura [02:01] 
+1

Toni Segura [02:01]
I'd prefer to keep it in emails

Sandro Mathys [02:01] 
Good, looks like we're in agreement and keep this as-is :simple_smile:

Toni Segura [02:01] 
and maybe a wiki page that talks about upcoming events :wink:

JF [02:02] 
works for me too , +1

Sandro Mathys [02:02] 
ah yes, that's somewhere on my long todo list :simple_smile: Feel free to create one, though - it's 

a wiki! :wink:

Toni Segura [02:02] 
@red: didn't we skip the moin moin vs middleman vs mediawiki?

Sandro Mathys [02:03] 
Alright, our hour is over and we'll adjourn the meeting here. We're nearly through our agenda, so 

hopefully people have more items for next week :wink:

Sandro Mathys [02:03]
@toni Yes, that one didn't make it this time. We'll discuss it next week for sure - or if you have 

an insight in all three options, feel free to start an educated discussion thread :simple_smile:

Sandro Mathys [02:05]
I'll follow up with the log, summary and action items on the mailing list. We'll meet again on 2 

Sandro Mathys [02:05]
Thanks for joining us everyone :simple_smile:

JF [02:06] 
thanks!

Sandro Mathys [02:07] 
Oh, and of course, I'll also set up the next meeting and announce it on the mailing list 

:simple_smile:
```