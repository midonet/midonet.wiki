```
Sandro Mathys [18:00] 
Community Council time! :simple_smile: Who's here?

Sandro Mathys [18:00] 
set the channel topic: Community Council: http://wiki.midonet.org/CommunityCouncil/Meetings/2015-06-16

Sandro Mathys [18:00] 
See the topic for the agenda :wink:

Sandro Mathys [18:01]
@channel it's okay to say hello now :simple_smile:

Jaume Devesa [18:01] 
Howdy

micucci [18:01] 
Ha~~i!

Sandro Mathys [18:02] 
hey boys :simple_smile:

Duarte Nunes [18:02] 
howdy

yamamoto [18:02] 
hello

Sandro Mathys [18:02] 
Yay, we are more people than last time *phew* :simple_smile:

Sandro Mathys [18:02]
Alright, this will probably be a quick one but let's get it started.

Sandro Mathys [18:02]
Joiners still welcome to say hi :simple_smile:

Galo [18:03] 
hello

Sandro Mathys [18:03] 
First up are the action items from the last meeting two weeks ago: http://wiki.midonet.org/CommunityCouncil/Meetings/2015-06-02/Summary#Action_Items

Sandro Mathys [18:03]
I didn't have time to draft blog guidelines yet, but I did work on the Planet quite much :simple_smile:

Sandro Mathys [18:04]
http://planet.midonet.org/

Jaume Devesa [18:04] 
Looks great @red

Sandro Mathys [18:04] 
There's two rather unimportant bugs, both with badges - but it's pretty much in its final state otherwise.

Sandro Mathys [18:05]
It's already on GitHub and GerrtiHub, so feel free to add your own blog through a review.

Sandro Mathys [18:05]
Instructions here: http://wiki.midonet.org/PlanetMidoNet

Sandro Mathys [18:05]
(they're also linked from the planet itself)

Sandro Mathys [18:06]
Hope we have a few blogs aggregated there soon, so it doesn't look like a single blog anymore when I more formally announce it soon :wink:

Adam Johnson [18:07] 
Looking nice!

Sandro Mathys [18:07] 
Thanks :simple_smile:

Jaume Devesa [18:07] 
I was ignorant about what was a Hackergochi

Jaume Devesa [18:08]
Most of the pictures in google are scary

Sandro Mathys [18:08] 
It's also very responsive (scales well to different kinds of devices / different resolutions) thanks to the CSS framework that I used: bootstrap (http://getbootstrap.com/).
Bootstrap, a sleek, intuitive, and powerful mobile first front-end framework for faster and easier web development.

Sandro Mathys [18:09]
So if no-one has any concerns or such, I'll leave it pretty much as is :simple_smile: Of course, the theme / templates are on GitHub/GerritHub as well :wink:

Sandro Mathys [18:10]
Okay, next is the Code of Conduct. As decided last week, I merged KDE's and Twitter's and the result is now here: http://wiki.midonet.org/CodeOfConduct

Sandro Mathys [18:10]
Really a copy paste plus replacing some terms (like KDE, Twitter or desktop) to match out project.

Sandro Mathys [18:11]
If no-one has any concerns, I'll consider this approved :simple_smile:

Sandro Mathys [18:13]
Good, next is the wiki debate...I've now started the discussion on the mailing list and I think we'll continue it there for another week.

Sandro Mathys [18:14]
I've had a look at MediaWiki and like it so far. I tried looking at Middleman, but installing the ruby gem failed on me...like ruby gems always do :confused:

Jaume Devesa [18:15] 
Typical answer from Ruby people is: 'use rvm!'

Sandro Mathys [18:15] 
Not sure I'd like to maintain anything gem based...so I might scratch that option from the list unless someone else volunteers to maintain it :wink:

Alexander Gabert [18:15] 
typical answer from it operations people: if you use rvm, your rootshell on production says 'bye bye'.

Sandro Mathys [18:16] 
but yea, first up is the discussion on the mailing list  - sticking with MoinMoin is still an option, even though I hate it a little bit more every other day I work with it :wink:

Sandro Mathys [18:16]
goot, that were all the action items from last time :simple_smile:

Sandro Mathys [18:17]
Next on the agenda is an "all-in-one review" without an owner...guessing that's wrt Puppet - so @devvesa?

Sandro Mathys [18:17]
that from you? :simple_smile:

Jaume Devesa [18:17] 
Yes. I am the owner

Sandro Mathys [18:17] 
good, what's the status then? :simple_smile:

Jaume Devesa [18:18] 
The status is the all-in-one is available and running in the midonet.org web

Jaume Devesa [18:18]
there are some issues, @adjohn created one: https://midonet.atlassian.net/browse/MDT-26

Jaume Devesa [18:18]
because VNC does not run

Jaume Devesa [18:19]
but well, I think that it has to be fixed (for sure), but it is not critical at all

Sandro Mathys [18:19] 
alright, sounds good :simple_smile:

Sandro Mathys [18:19]
thanks for implementing that @devvesa!

Jaume Devesa [18:19] 
not too much feedback... which I don't know if it is good or bad

Jaume Devesa [18:20]
Also, the wiki page has been updated: http://wiki.midonet.org/MidoNet-allinone

Jaume Devesa [18:20]
Before, it assumed that you were using a vagrant. Now this assumption is out and, even though it needs more steps, I feel like is more flexible

Jaume Devesa [18:21]
for other non-dev environments

Sandro Mathys [18:21] 
Well, I put the "Getting Help" just after the "Quickstart" on the homepage (it was much further down before), so hopefully people now where to complain if they hit issues :simple_smile:

Sandro Mathys [18:21]
yea, I like the new instructions quite much :simple_smile:

Jaume Devesa [18:21] 
great! thanks :simple_smile:

Sandro Mathys [18:22] 
Alright, that's everything right?

Sandro Mathys [18:23]
Next and last topic on the agenda is the "ask" / question-answer platform.

Alexander Gabert [18:24] 
please invite everyone in the OSS community to send in openstack talks about their experience with midonet and network virtualization

Alexander Gabert [18:24]
it doesnt have to be a big shiny talk

Sandro Mathys [18:25] 
@adjohn Pointed out, that we're currently linking to Stack Overflow, but the MidoNet tag actually can't be used right now because it would need to be created by someone with a lot of "reputation [points]" first.

Sandro Mathys [18:25]
@alexander we can discuss that during Open Floor time later :simple_smile:

Jaume Devesa [18:25] 
I feel like we shouldn't put efforts on this, yet

Sandro Mathys [18:26] 
It's also been pointed out by @toni, that all the Stack Exchange platforms are closed-source :disappointed:

Jaume Devesa [18:26] 
People working on MidoNet small, and mailing lists should be enough, to me

Sandro Mathys [18:26] 
So we'd like to suggest setting up our own askbot instead :simple_smile:

Sandro Mathys [18:26]
https://askbot.com/

Jaume Devesa [18:27] 
Moreover, MidoNet is a complex product. I think to have an active conversation on those places, it should be a big base of users

Sandro Mathys [18:27] 
Seriously guys, stick to the topic!

Jaume Devesa [18:27] 
I am talking about this!

Jaume Devesa [18:27]
:simple_smile:

Sandro Mathys [18:27] 
ah :simple_smile: sorry

Sandro Mathys [18:28]
thought you were talking about @alexander's input

Jaume Devesa [18:28] 
No, no. I have my @alexander filter put it on :wink:

Sandro Mathys [18:28] 
wise man :wink:

Sandro Mathys [18:28]
In that case, it's valid input of course :simple_smile:

Adam Johnson [18:29] 
The mailing list is not getting any traction

Sandro Mathys [18:29] 
So you're saying, that mailing lists and Slack should be good enough, and we should not get an askbot / other platform, then?

Adam Johnson [18:29] 
It is comprised mostly of Midokura employees right now.  Slack has nearly 2x the registered users

Adam Johnson [18:30]
and I feel that mailing lists do not offer a great interface for finding issues that others faced

Jaume Devesa [18:30] 
Uhm... is there a way to put an Slack / Ask-StackExchange integration?

Sandro Mathys [18:30] 
I don't mind much either way, but a question-answer platform might be a lower barrier than mailing lists but be as asynchronous

Adam Johnson [18:30] 
Askbot has voting, and markers to indicate which response was the helpful response

Jaume Devesa [18:31] 
It would be good some kind of alert here, then. I think we can not be aware of all the channels being so small community

Sandro Mathys [18:31] 
the problem with Slack integrations (aka bindings) is: we only have a very limited number available, before Slack becomes expensive

Adam Johnson [18:31] 
I think we could put an alert here if there's a post to Ask

Adam Johnson [18:31]
@red: we can use a bot

Adam Johnson [18:31]
like Hubot

Adam Johnson [18:32]
you get unlimited Hubot integrations. just ignore Slack integrations here.

Sandro Mathys [18:32] 
I see

Adam Johnson [18:32] 
Treat it like IRC in that regard

Sandro Mathys [18:32] 
Figure someone has to do that, then :simple_smile: We also need a meeting bot and a log bot :wink:

Jaume Devesa [18:32] 
I'm +1 on a #ask channel on slack, then

Adam Johnson [18:33] 
Someone will have to volunteer to code it if one doesn't exist

Jaume Devesa [18:33] 
I'm +100 on log bot

Adam Johnson [18:33] 
logbot should be easy :simple_smile:

Jaume Devesa [18:34] 
We need a log server, too

Jaume Devesa [18:34]
like eavesdrop.openstack.org

Jaume Devesa [18:34]
(that should be easy too)

Sandro Mathys [18:34] 
I guess I can take a look at it...now that the planet is done, there's an empty spot on my todo list :wink: But there's also the wiki stuff and other things on there, so it won't happen soon.

Adam Johnson [18:34] 
Yeah, I think the normal logbots can support that

Sandro Mathys [18:35] 
But if someone else has some cycles, feel free to take the task :simple_smile:

Adam Johnson [18:35] 
At least we can start by getting Askbot up and running, and work on the bot next

Sandro Mathys [18:35] 
yes

Adam Johnson [18:36] 
At least askbot has an API: http://askbot.org/doc/api.html

Sandro Mathys [18:37] 
Alright, so can we agree on replacing the (quasi-dead) link to Stack Overflow with our own askbot?

Adam Johnson [18:38] 
+1

Jaume Devesa [18:39] 
+1

Sandro Mathys [18:40] 
Hm, askbot is in all Fedoras and EPEL 6, need to ask the maintainers whether they'd be willing to maintain in for EPEL 7 as well, that would make installing and maintaining the service much simpler :simple_smile:

Sandro Mathys [18:40]
alright, I'll try to set up our own askbot soon-ish then :simple_smile:

Adam Johnson [18:40] 
or you use pip easy_install

Sandro Mathys [18:41] 
:simple_smile:

Sandro Mathys [18:41]
That's been the last topic, so time to open the floor :simple_smile:

Sandro Mathys [18:41]
@alexander: want to bring that topic up again?

Jaume Devesa [18:42] 
turning off @alexander filter

Sandro Mathys [18:44] 
Well, seems it was about asking the community to give talks about MidoNet - and yes, that's a good idea. I planned to set up a wiki page or something where we list all the events and CFP dates but that will take a while - but we can ask people without a list for now :simple_smile:

Sandro Mathys [18:45]
Another open floor topic: I probably won't be able to join/chair next week's meeting. Anyone else want to chair it, or should we cancel it for once?

Adam Johnson [18:46] 
I'll take it on, assuming I'm free.  I'll let you know later!

Sandro Mathys [18:47] 
Hm, looking at my calendar again, I might just be lucky and be able to hold it, though...I'll check again and let the mailing list know :simple_smile:

Sandro Mathys [18:47]
other topics?

Sandro Mathys [18:48]
If not, we'll adjourn here :simple_smile: Hope people have new topics for the agenda, or we don't even need next weeks meeting :wink:

Sandro Mathys [18:50]
By the way, in case you missed it: we're in the process of scheduling developers meetings. One (integrations) is already on the calendar, another is added soon. A third one is still looking for a chair :simple_smile:

Sandro Mathys [18:50]
Integrations Meeting is detailed here: http://wiki.midonet.org/Integration%20Meetings - the first one happened only just hours ago :simple_smile:

Sandro Mathys [18:51]
Okay, meeting adjourned. Don't forget to add your on-topic blogs to the Planet! :simple_smile:

Sandro Mathys [18:51]
thanks for joining us today, everyone :simple_smile:

Jaume Devesa [18:54] 
thanks!
```