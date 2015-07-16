```
Sandro Mathys [17:59] 
set the channel topic: Community Council - Agenda: http://wiki.midonet.org/CommunityCouncil/Meetings/2015-07-14

Sandro Mathys [18:00] 
@here who's here for the community council meeting?

Galo [18:00] 
me

yamamoto [18:00] 
hi

dmd [18:01] 
hello!

Ivan Kelly [18:01] 
:hand:

Carmela Rubiños [18:01] 
hi!

Alex Bikfalvi [18:01] 
hi

Sandro Mathys [18:01] 
That was quick :smile:

Sandro Mathys [18:01]
ICYMI, agenda is here: http://wiki.midonet.org/CommunityCouncil/Meetings/2015-07-14 (edited)

Sandro Mathys [18:02]
For some reason, all the agenda items say I'm the owner, so we need either to have more people add topics or delegate more work :wink:

Sandro Mathys [18:02]
Let's start with looking back at the last meeting's action items: http://wiki.midonet.org/CommunityCouncil/Meetings/2015-07-07/Summary#Action_Items (edited)

JF [18:03] 
hi!

Toni Segura [18:03] 
I meant, I'm here

Sandro Mathys [18:04] 
We'll discuss MidoNet Blog Guidelines as a separate point in a moment. (edited)

Sandro Mathys [18:05]
Migration to GitHub wiki has begun - thanks to @adjohn. But we still have lots to do, so keep working on the old wiki in the meantime.

Sandro Mathys [18:05]
Of course, more helping hands are welcome. Just pick a page from the wiki and convert/move it. New wiki is at https://github.com/midonet/midonet/wiki

GitHub
midonet/midonet
midonet - MidoNet is an Open Source network virtualization system for Openstack clouds

ryu [18:05] 
hi

Toni Segura [18:05] 
Blug? (edited)

Sandro Mathys [18:06] 
Blog :stuck_out_tongue:

Sandro Mathys [18:06]
there :stuck_out_tongue:

Sandro Mathys [18:07]
@toni you offered to set up Askbot but were distracted with more important things - any progress since last week?

Toni Segura [18:07] 
sadly no

Sandro Mathys [18:07] 
alright, we'll revisit in a week :wink:

Toni Segura [18:07] 
ok

Sandro Mathys [18:08] 
Next on the action items is the t-shirt design contest...but I didn't even have time to come up with an idea for it. So we'll have to revisit this as well. If anyone has input on this (or the t-shirt design itself), let me know any time :wink:

Toni Segura [18:08] 
idea for the contest of for the shirt? (edited)

Sandro Mathys [18:09] 
both :simple_smile:

Sandro Mathys [18:10]
And, last for the action items, I think @jf did not yet find the time to schedule release meetings as well - damn, we must have had a busy week :simple_smile: We did have a release in the meantime, though - which brings us to today's agenda.

Sandro Mathys [18:11]
ICYMI, MidoNet 2015.06 has been released: http://wiki.midonet.org/ReleaseNotes2015.06

JF [18:11] 
it’s on the list, I will send an email to organize the release meetings :simple_smile:

Sandro Mathys [18:11] 
A blog post about it will follow soon (thanks @jf!)

Adam Johnson [18:11] 
:fireworks:

JF [18:11] 
that too :smile:

Sandro Mathys [18:11] 
Congratulations to everyone involved with the release! :simple_smile:

JF [18:11] 
congrats everyone!

Sandro Mathys [18:12] 
Next up, I'd like to remind everyone of the OpenStack Summit Tokyo CFP - deadline is soon. July 15 by midnight (PDT) I think.

Toni Segura [18:13] 
Already sent a proposal :simple_smile:

Sandro Mathys [18:13] 
yes  "CURRENTLY ACCEPTING PRESENTATION SUBMISSIONS UNTIL JULY 15TH, 2015, 11:59 PM PDT" https://www.openstack.org/summit/tokyo-2015/call-for-speakers/ (edited)

Sandro Mathys [18:13]
So everyone submit lots of talks on MidoNet :smile:

Sandro Mathys [18:14]
and hurry up :stuck_out_tongue:

Sandro Mathys [18:14]
As mentioned, I finally drafted the blog usage guidelines: http://wiki.midonet.org/BlogUsageGuidelines

Sandro Mathys [18:14]
You might remember, that last week I only had the bullet points, now I've added some text around them :wink:

Sandro Mathys [18:16]
They're basically supposed to keep blog.midonet.org on-topic, and interesting for "casual readers" that are interested in major news but not anything anyone in the community is musing.

Sandro Mathys [18:16]
For the latter, we have planet.midonet.org which you're still all invited to add your blog to :simple_smile:

Toni Segura [18:16] 
I have to set up my blog one of these days

Sandro Mathys [18:16] 
So, thouhgs on those guidelines?

Sandro Mathys [18:17]
or votes on putting them into effect?

Sandro Mathys [18:18]
@here any comments / votes? :stuck_out_tongue:

Toni Segura [18:19] 
I'd just add that downloadables should be in open formats

Toni Segura [18:19]
otherwise +1

yantarou [18:20] 
looks good to mee, too

Sandro Mathys [18:23] 
Added a rule "Must only contain publicly accessible links and downloads must come in open formats." is that okay?

Toni Segura [18:23] 
perfect, thanks

Sandro Mathys [18:23] 
Thanks for the input :simple_smile:

Sandro Mathys [18:23]
Still okay with you @yantarou?

yantarou [18:23] 
of course

Sandro Mathys [18:23] 
Alright, I'll remove the "Work in progress" note then :simple_smile:

Toni Segura [18:24] 
:wink:

Sandro Mathys [18:24] 
That brings us to the last point for today already (unless someone has something for the open floor later on).

Sandro Mathys [18:25]
I propose we introduce a Lazy Consensus decision making rule.

Sandro Mathys [18:26]
Basically, we sometimes can't make proper decisions, because we lack votes. While we don't have any quorum rules, I still felt we should not make decisions based on only a very few votes (or even only few people present) - I always assumed we would only make decisions with a "good number" of people present and voting.

Sandro Mathys [18:27]
However, in the recent weeks, we often had no or very response at all - both on mailing lists and meetings (some topics were covered on both, multiple times - with no reaction). So for these situations, I propose we add a lazy consensus decision making rule similar to one that the Fedora Project's governance bodies are often using.

Sandro Mathys [18:28]
Citing from their wiki: "Many of our decisions can be made through "lazy consensus". Under this model, an intended action is announced on the mailing list, discussed, and if there is no controversy or dissenting views with a few days, simply done."

Toni Segura [18:28] 
can you explain more about it?

Toni Segura [18:28]
oh, I like it enough

Toni Segura [18:28]
what's the few days 'few'?

Sandro Mathys [18:29] 
So basically, when opening a decision making discussion on the mailing list (maybe after it was punt there from the chat meeting), the author can request lazy consensus and set a fair time period for it.

Sandro Mathys [18:30]
We can define the required time period if we want - in Fedora they seem to manage without a definition.

Adam Johnson [18:30] 
+1

Sandro Mathys [18:31] 
But abuse of it (lazy consensus in 10s!), would be against the CodeOfConduct I guess.

Toni Segura [18:31] 
ok

Toni Segura [18:31]
+1

Toni Segura [18:31]
10 days?

ryu [18:31] 
+1

Sandro Mathys [18:32] 
Not sure what a good period is, if we think we need to define one

ryu [18:32] 
a week?

Sandro Mathys [18:33] 
6 days would be good so something can be brought up on the mailing list after a meeting and the result is clear at the next meeting. But if someone is off for a week for whatever reason, it might be too short.

Toni Segura [18:33] 
7-10 days are good for me

Toni Segura [18:33]
7 days counting the day of mailing

Toni Segura [18:33]
is the same as your 6 :wink:

yantarou [18:34] 
what about "until next council". if the 2nd council doesn't give a majority decision, then go for lazy consensus.

Sandro Mathys [18:34] 
So maybe a period that is longer than one week but shorter than two weeks (i.e. only "skip" one meeting)

yantarou [18:34] 
ah, ok in case of mailing there's no council

ryu [18:34] 
i have a feeling obvious decisions may not require waiting 7~10 days

Sandro Mathys [18:35] 
and not so obvious ones should get concerns raised fast?

ryu [18:35] 
like ditching git for bzr  ( @toni would respond in less than 10 seconds)

Toni Segura [18:35] 
:stuck_out_tongue:

ryu [18:35] 
no matter where he is in the world

Toni Segura [18:35] 
absolutely

Toni Segura [18:36]
I'll make a bot for that

ryu [18:36] 
well 7~10 works for me

ryu [18:36]
as long as everyone is ok with waiting that long for all decisions

Toni Segura [18:36] 
the bot will link to http://www.nooooooooooooooo.com/
star wars, star wars lightsabers,star wars lightsaber,darth vader,star wars light saber,star wars clone wars,star war,darth vader pictures,darth vader,r2d2,yoda,vader,anakin,darth vader lightsaber,stormtrooper,darth vader lightsaber,jedi,padme,sith,darth maul,darth vader clone,unleashed darth vader,wars darth vader,rebelscum star wars,droid star wars,grievous star wars,clone trooper,star wars darthvader,star wars luke skywalker,chewbacca star wars,star wars emperor,star wars anakin darth vader,boba Show more...

Toni Segura [18:36]
everytime bzr is mentioned

Toni Segura [18:36]
:stuck_out_tongue:

Sandro Mathys [18:37] 
If we define it, I think we should give an exact number. So 10 days (as in 240h)? (edited)

yantarou [18:38] 
+1

Sandro Mathys [18:38] 
...from the time requesting lazy consensus by email. (edited)

ryu [18:38] 
+1

Toni Segura [18:39] 
+1 and it would be awesome if there is a countdown page :stuck_out_tongue: (edited)

Sandro Mathys [18:39] 
I've seen no disagreement, so let's go with that. I'll find a place to document it :wink:

Sandro Mathys [18:39]
And @toni volunteers to create an automatic countdown, nice!

Sandro Mathys [18:39]
:stuck_out_tongue:

Sandro Mathys [18:40]
Alright, that's it from the agenda for today :simple_smile:

Toni Segura [18:40] 
well, I propose a lazy voting on it being jaume
:-1:1  

Sandro Mathys [18:40] 
Anything else we need to discuss?

Toni Segura [18:40] 
:simple_smile:

Toni Segura [18:40]
let's see if he notices

Sandro Mathys [18:40] 
seems you already got voted down on the lazy consensus there :stuck_out_tongue:

Sandro Mathys [18:41]
open floor - anyone, anything?

Sandro Mathys [18:41]
Alright, if not, we'll adjourn the meeting and I hope to see everyone again next week! :simple_smile:

Sandro Mathys [18:42]
Next meeting is on July 21 at 16:00 UTC :simple_smile:

Toni Segura [18:42] 
ok, thanks

Toni Segura [18:42]18:42
until next week :wink:

yantarou [18:42] 
see you ..

Sandro Mathys [18:42] 
Agenda here, if you want to add something: http://wiki.midonet.org/CommunityCouncil/Meetings/2015-07-21

ryu [18:42] 
thanks!  bye!

Sandro Mathys [18:43] 
And I'll send around the log/summary and invitation like always.

Sandro Mathys [18:43]
Thanks everyone!
```