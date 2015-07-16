```
Sandro Mathys [00:59] 
set the channel topic: Community Council - Agenda: http://wiki.midonet.org/CommunityCouncil/Meetings/2015-07-07

Sandro Mathys [01:00] 
Alright, let's get started with the Community Council Meeting :simple_smile: Who's around?

aojeam [01:00] 
hi

Jaume Devesa [01:00] 
is around

albert [01:00] 
I’m here too

Sandro Mathys [01:01] 
Before handing of to @jf, let's go through the action items from the last meeting: http://wiki.midonet.org/CommunityCouncil/Meetings/2015-06-16/Summary#Action_Items

Sandro Mathys [01:01]
So I started working on the MidoNet Blog (blog.midonet.org) usage guidelines, but didn't get far before becoming busy with other things.

Toni Segura [01:02] 
oしo

Sandro Mathys [01:02] 
Here's some rough ideas: http://wiki.midonet.org/BlogUsageGuidelines

Toni Segura [01:02] 
I'm here

Sandro Mathys [01:02] 
if there's something that seems very wrong right now, let me know - otherwise I hope to have more next week :simple_smile:

Toni Segura [01:03] 
looks very good to me

Toni Segura [01:03]
:wink:

Toni Segura [01:03]
good work

Sandro Mathys [01:04] 
Otherwise, wiki is next up. So we found out most people would like to get rid of MoinMoin

Sandro Mathys [01:04]
thanks @toni :simple_smile:

lucas [01:04] 
o/

Sandro Mathys [01:05] 
We've also been under a spam attack for the past week or two - and while it's hard to prevent them independent of the wiki software, MoinMoin is also very bad at reverting the damage

Sandro Mathys [01:05]
So one more reason to look at alternatives.

Sandro Mathys [01:06]
I've reached out to the mailing list to discuss them, but there hasn't been any response :disappointed: We discussed them already at the last meeting some.

Toni Segura [01:06] 
the wiki is dead, long live the wiki

Toni Segura [01:06]
I vote for mediawiki

Sandro Mathys [01:06] 
The options we came up with were MediaWiki, Middleman and GitHub Wikis

Sandro Mathys [01:07]
Middleman is actually a static site generation framework and while we found out that some smaller Red Hat communities use them, truth is they only do because no-one but a few devs were editing the wiki anyway.

Sandro Mathys [01:07]
I do hope we'll find other contributors to the wiki as well, so I think that wouldn't serve us well.

Toni Segura [01:07] 
that's exactly right

Toni Segura [01:08]
and github wikis suffer of a similar fault, IMHO

Sandro Mathys [01:08] 
Having to commit changes through git will also raise the barrier particularly for small/quick fixes

Sandro Mathys [01:09]
Exactly, GitHub wikis are similar in that - plus, they are distributed, e.g. we could have one per repository but not one for the whole midonet group. That would most likely be very confusing.

Sandro Mathys [01:10]
Both solutions are also rather missing things like wiki categories and other such powerful tools, so not very ideal.

Jaume Devesa [01:10] 
mediawiki +1

Sandro Mathys [01:10] 
While MediaWiki might not be perfect either, I agree with @toni that it's our best  choice :simple_smile:

Sandro Mathys [01:10]
If someone thinks differently, let us know your arguments now :simple_smile:

yantarou [01:11] 
mediawiki +1

Toni Segura [01:11] 
speak now...

Toni Segura [01:11]
or forever hold your peace

Sandro Mathys [01:11] 
We currently have ~80 wiki pages, so migration shouldn't be too hard :simple_smile: Even though history and original editors will probably be lost.

Sandro Mathys [01:12]
And people will have to register again :simple_smile:

albert [01:12] 
I don’t have strong opinion, what ever is easiest to maintain

Sandro Mathys [01:12] 
Not sure how many people have registered anyway - the number of people who created pages is <10

Sandro Mathys [01:13]
Well, MediaWiki needs a server and a database - so it's not the easiest from the maintenance side.

Sandro Mathys [01:13]
System maintenance that is. Content maintenance is probably easiest with MediaWiki.

yantarou [01:14] 
If no one else shouts for, I volunteer to setup and maintain it. Would be good to have a 2nd person involved though.

Toni Segura [01:14] 
@red: would it be possible to use openid?

Sandro Mathys [01:14] 
Nice, thanks @yantarou :simple_smile: Happy to help :simple_smile:

Toni Segura [01:15] 
or do you think that for spam it will be better if you keep the registry manual

Toni Segura [01:15]
with approval from you

Toni Segura [01:15]
(maybe the second option will be better)

Sandro Mathys [01:15] 
@toni good point, I would like that as well. Plus maybe social media based logins, if possible.

yantarou [01:15] 
I think for now we should go with manual registration. If that get's to much of  a burden we can consider Open ID.

albert [01:16] 
+1 @yantarou

Galo [01:16] 
+1

Sandro Mathys [01:17] 
Not sure about Open ID, but I think the possibility to log in with FB/Twitter/Google+/GitHub would lower the barrier for many so if it's not too hard to do, I think we should look into it.

Toni Segura [01:17] 
@yantarou: +1

Galo [01:17] 
I personally prefer incremental steps

Adam Johnson [01:17] 
Please try to stick with Github ID if possible

Adam Johnson [01:17]
we use that to track contributors..

Toni Segura [01:17] 
I would maybe have social login but with manual confirmation

Sandro Mathys [01:18] 
But manual registration should always be possible, I guess so we can get started with that

Sandro Mathys [01:18]
@toni: confirmation as in approval by an admin, or what kind of confirmation?

Sandro Mathys [01:19]
@adjohn: uh...that would not be very friendly towards non-developers :disappointed:

Adam Johnson [01:19] 
@red: is it hard to sign up for a github account?

yantarou [01:19] 
@red some kind of interaction that cannot easily be automated by e.g. a spam bot script

Toni Segura [01:19] 
@red: some person pinging you on slack

Sandro Mathys [01:19] 
@adjohn: no, but it's easier not to sign up for something new at all

Toni Segura [01:20] 
saying, I just registered

Toni Segura [01:20]
can you approve

Toni Segura [01:20]
?

Toni Segura [01:20]
I believe in that kind of captcha

Adam Johnson [01:20] 
How about just a simple deployment at first, with captchas, and if we see spam we can lock it down

Toni Segura [01:21] 
alright

Sandro Mathys [01:21] 
yea, I wouldn't want manual approval until really necesary

Sandro Mathys [01:22]
I'll check what options we have for login with @yantarou and post it to the mailing list or bring it up here next week, alright?

Adam Johnson [01:22] 
Sorry to backtrack, but did we rule out Github wikis for some reason?

Adam Johnson [01:23]
It has inline editing, not requiring the use of Git

yantarou [01:24] 
sounds gtm (edited)

Adam Johnson [01:24] 
https://help.github.com/articles/about-github-wikis/
Just as writing good code and great tests are important, excellentdocumentation helps others use and extend your project.Every GitHub repository comes equipped with a section for hosting do…

Sandro Mathys [01:24] 
Well, that's true. But it's still confusing because they are per repository and not per group.

Sandro Mathys [01:25]
And they seem generally be designed for small wikis/projects (therefore per repository) - they lack powerful options.

Adam Johnson [01:25] 
It's not removing discovery of the wiki though.. wiki.midonet.org can point to the main wiki

Adam Johnson [01:25]
just put it all in midonet/midonet

Adam Johnson [01:25]
What powerful options do we use in a wiki?

yantarou [01:26] 
I personally want to use subscription feature to "watch" a page.

Adam Johnson [01:26] 
https://github.com/midonet/midonet/wiki

GitHub
midonet/midonet
midonet - MidoNet is an Open Source network virtualization system for Openstack clouds

Adam Johnson [01:26]
It's already there

Sandro Mathys [01:27] 
Right now? Not many, partly because they're hard to use with MoinMoin and partly because they make more sense as we grow

Sandro Mathys [01:29]
Well, whatever people think works :simple_smile: Earlier, we had many +1 for MediaWiki so unless people change their minds....

Sandro Mathys [01:31]
Looks like people dozed off :disappointed:

Adam Johnson [01:31] 
Ok, was just thinking that it would be nice to have a single sign on for everything (Github ID)

Adam Johnson [01:31]
and it would alleviate us from managing another piece of infrastructure

Adam Johnson [01:31]
But if there are flaws (I don't really understand what) then it's fine to move on

Sandro Mathys [01:31] 
Guess I can agree with these points :simple_smile:

Galo [01:32] 
I personally prefer GH, less systems, no infra maintenance

Sandro Mathys [01:33] 
Can GitHub wiki do categories? That's one point I haven't found out yet

Galo [01:33] 
do we need categories?

Galo [01:33]
what do categories achieve that pages don't

Galo [01:33]
?

yantarou [01:33] 
guys, are we starting the discussion from 0 now (again)? (edited)

albert [01:33] 
sounds like xD

Sandro Mathys [01:33] 
well, it's a crucial decision - but yes, we've had this discussion for a couple of times already

Galo [01:34] 
I haven't seen any real discussion above

Galo [01:34]
other than spam

Galo [01:34]
and notes re. features

yantarou [01:34] 
that has been on the agenda since weeks.

Galo [01:34] 
yes, I was in the first meeting, I proposed GH weeks ago

Sandro Mathys [01:34] 
yea, the problem is that people don't reply on the mailing list :disappointed:

Galo [01:35] 
my point is similar to what I think Adam is saying, I favour simplicity. GH is simpler. I could pay complexity for more features, but *only* if we do need the features

Galo [01:35]
I haven't seen any concrete argument for why we need more complex features than those offered by GH

Galo [01:35]
but if there are do go ahead with mediawiki

Toni Segura [01:35] 
so we'd have to have a wiki repo

Toni Segura [01:35]
is that right?

Galo [01:36] 
no, as was said before, stick everything in /midonet/midonet

Adam Johnson [01:36] 
That can work, if you want to keep it neutral from the other repos

Galo [01:36] 
which is the obvious destination for midonet

Toni Segura [01:36] 
ok

Adam Johnson [01:36] 
midonet/wiki

Galo [01:36] 
or, another repo, equally fine

Toni Segura [01:36] 
better midonet/midonet

Adam Johnson [01:36] 
either way is good, right..

Toni Segura [01:36] 
not like

Adam Johnson [01:36] 
It's already there, ready to go :simple_smile:

Toni Segura [01:36] 
but I can live with it :stuck_out_tongue:

Sandro Mathys [01:36] 
Alright, if people think it's good enough and easier to maintain, let's try GitHub Wiki then :simple_smile:

Galo [01:37] 
I +1 obviously :simple_smile:

Sandro Mathys [01:37] 
I'll try a migration...maybe I now better where the weaknesses are later :wink:

Adam Johnson [01:37] 
:simple_smile:

Sandro Mathys [01:37] 
Let's move on in the agenda

Sandro Mathys [01:38]
askbot: didn't get to it yet (or rather, it's messier to set up than expected) - and I also came up with a new discussion around it, but we have more important things on the agenda, so let's leave action items.

Sandro Mathys [01:38]
@jf still there? :simple_smile:

JF [01:38] 
yes

Sandro Mathys [01:39] 
we have a release pending, so I think we move to "Requirement and scheduling a release meeting"

Toni Segura [01:40] 
@red: I did some work on the askbot setup

JF [01:40] 
this point should be fast from my side

Toni Segura [01:40] 
I just didn't get around to finishing it either

Sandro Mathys [01:40] 
@jf hit us :simple_smile:

Sandro Mathys [01:40]
@toni: got it :simple_smile:

JF [01:42] 
we need to get organize for the change of version number,

JF [01:42]
we will need the input from the people involved in CI and deployment tools

Sandro Mathys [01:43] 
for those who didn't follow the mailing list: we plan to move from YYYY.MM to X.Y.Z versioning with the september release :simple_smile:

JF [01:43] 
and we also start to do patch releases :simple_smile:

Sandro Mathys [01:43] 
So instead of 2015.09 it would become 5.0.0

Toni Segura [01:43] 
is the issue with upgrading after the change addressed?

JF [01:44] 
yes, that’s one of the point, we should list them

JF [01:44]
vdo, micucci and xavi.leon can probably help :wink:

Sandro Mathys [01:44] 
Nothing is addressed yet, since we have yet to get 2015.06 out and it's a change that's going to happen afterwards :simple_smile:

JF [01:44] 
yes

Adam Johnson [01:45] 
Can we at least learn from another project who made the same change?

Sandro Mathys [01:45] 
All of OpenStack is doing that change, so I guess yes

Adam Johnson [01:45] 
Great

Sandro Mathys [01:46] 
Hard to filter their thoughts/issue with the change out, though

JF [01:47] 
I will start a thread on the ML to list the changes that needs to happen

Sandro Mathys [01:47] 
great :simple_smile:

JF [01:47] 
please contribute :simple_smile:

JF [01:48]
in order to organize the patch releases, we should have regular release meetings,

JF [01:49]
we could start with once a month to avoid creating too many extra meetings

JF [01:49]
thoughts?

Sandro Mathys [01:50] 
Sounds good - not only for patch but also future regular releases. Why don't you propose a date/time on the dev mailing list? (edited)

JF [01:52] 
ok, perfect, I’ll suggest it

Sandro Mathys [01:52] 
(and create wiki pages and such, like we have for the other meetings)

Sandro Mathys [01:52]
Alright, we're running out of time - let me run through two quick agenda items before we close  this.

Sandro Mathys [01:53]
First is a reminder, that the OpenStack Summit Tokyo CFP is closing soon!

Sandro Mathys [01:53]
I would like to encourage everyone to submit a MidoNet talk or two at https://www.openstack.org/summit/tokyo-2015/call-for-speakers/

Sandro Mathys [01:54]
Deadline is July 15 :simple_smile:

Sandro Mathys [01:55]
And speaking of OpenStack Summit Tokyo, we'd like to have even cooler community t-shirts to give away this time - so looking for cool designs! Let me know if you have any ideads :simple_smile:

Adam Johnson [01:56] 
Maybe a design contest?

Sandro Mathys [01:56] 
Might turn this into a contest, if we have a few talented engineers :wink:

Sandro Mathys [01:56]
s/engineers/designers/

Sandro Mathys [01:56]
dealing with engineers too much :stuck_out_tongue:

Sandro Mathys [01:57]
So you guys have a head-start, before we launch a contest of some sorts :wink:

Sandro Mathys [01:57]
Last but not least, in case you missed it: the OpenStack release after Liberty will be called Meiji

Sandro Mathys [01:57]
And with that, we'll adjourn this meeting unless someone has something urgent :simple_smile:

Sandro Mathys [01:58]
Sorry we didn't get through more of the agenda this time, but at least it won't be empty next time :wink:

Sandro Mathys [01:59]
If people did more discussion on the mailing list, we could safe much time here...so I encourage everyone to participate more on the lists :simple_smile:

Sandro Mathys [01:59]
Just in the unlikely case someone doesn't know yet, they can be found here: http://lists.midonet.org/listinfo :wink:

Sandro Mathys [02:00]
Alright, meeting adjourned. Thanks everyone for joining us and see you again next week at 09:00 UTC!

Galo [02:00] 
byes

Sandro Mathys [02:00] 
I'll send around the summary/log and invitation for next week like always :simple_smile:
```