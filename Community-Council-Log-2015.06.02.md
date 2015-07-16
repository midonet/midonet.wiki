```
fernando [17:24] 
joined #meetings

Sandro Mathys [17:32] 
@channel 3rd community council meeting in ~30 minutes. Agenda: http://wiki.midonet.org/CommunityCouncil/Meetings/2015-06-02 - I'll have to leave a bit ahead of time today, but looks like we're in for a short meeting anyway. :simple_smile:

lucas [17:32] 
joined #meetings

Sandro Mathys [17:37] 
new faces, excellent :simple_smile:

Sandro Mathys [18:01] 
Welcome to our 3rd meeting everyone, let's see who's here - roll call! :simple_smile:

Sandro Mathys [18:01]
Agenda is still here: http://wiki.midonet.org/CommunityCouncil/Meetings/2015-06-02 :wink:

JF [18:01] 
good day everyone!

lucas [18:01] 
o/

tomoe [18:01] 
o/

yantarou [18:02] 
o/

Jaume Devesa [18:02] 
hi!

micucci [18:02] 
joined #meetings

Galo [18:02] 
hello

Sandro Mathys [18:02] 
so many new faces, great :simple_smile:

micucci [18:02] 
here

Ivan Kelly [18:02] 
o/

Sandro Mathys [18:02] 
keep saying hi if you're joining while we move on already :simple_smile:

Sandro Mathys [18:03]
So first up are action items from last meeting: http://wiki.midonet.org/CommunityCouncil/Meetings/2015-05-26/Summary#Action_Items

Sandro Mathys [18:03]
starting with CodeOfConduct - we had a discussion on the mailing list and it seems people like the CoC of KDE and Twitter

Sandro Mathys [18:04]
(we decided to copy the CoC of another project earlier, in case you missed it)

Sandro Mathys [18:04]
KDE: https://www.kde.org/code-of-conduct/
KDE Homepage, KDE.org

Sandro Mathys [18:04]
Twitter: https://engineering.twitter.com/opensource/code-of-conduct

Twitter Engineering
Open Source Code of Conduct | Twitter Engineering
This Code of Conduct covers our behavior as members of the @TwitterOSS community and governs how we behave in any open source communication forum. Likewise, we expect it to be honored by everyone else who participates in the @TwitterOSS community. We strive to:

Sandro Mathys [18:06]
so the KDE one is rather long, but that's mostly because they try to make every point very clear, even for people from different backgrounds and people who might be challenged by speaking a foreign language

guillermo [18:06] 
hello

Sandro Mathys [18:06] 
on the other hand, Twitter's tries to be short and concise - hoping people understand anyway :simple_smile:

Sandro Mathys [18:07]
in content, both seem very similar - without having analysed every word :simple_smile:

micucci [18:07] 
I don't mind the extra verbiage in KDE's.  I think it's helpful to elaborate on what each term means

micucci [18:07]
It seems to put things into simple terms...

Sandro Mathys [18:08] 
both are licensed freely (copyleft / CC-whatever) so we're free to copy them for our own purposes :simple_smile:

Sandro Mathys [18:08]
+1 @micucci

Ivan Kelly [18:09] 
kde's says nothing about diversity

micucci [18:10] 
It has a little blurb here: "We do not tolerate personal attacks, racism, sexism or any other form of discrimination. "  but that seems to be the only word on the matter

Ernest Artiaga [18:10] 
hi

Sandro Mathys [18:10] 
yes, because Twitter's diversity statement is not really about conduct IMHO

Sandro Mathys [18:11]
it's more of a "by the way" statement

Ivan Kelly [18:12] 
usually it's the first thing brought up when there is a breach of the CoC in that way though, that the org in question didn't have a diversity statement

Sandro Mathys [18:12] 
KDE says everyone must feel welcome and such - which is the same in the end

micucci [18:14] 
Basically, it boils down to "don't bring up personal issues and characteristics which are irrelevant to the discussion"

micucci [18:15]
For example, one's technical experience MIGHT actually matter.  One's race or sexual orientation will never matter in this field... (in terms of being relevant to any technical discussion) (edited)

Ivan Kelly [18:16] 
there's a difference to saying "don't be sexist/racist/etc", than "be welcoming to people of a different sex/race/etc" than you. Everyone has this idea that tech is a pure meritocracy, but often subconscious biases leak in

Sandro Mathys [18:17] 
I don't have a strong opinion in this regard either way but generally prefer the KDE CoC. How about Taking the KDE CoC and adding Twitter's diversity statement at the bottom?

micucci [18:17] 
@ivankelly: good points (edited)

yantarou [18:17] 
@red: good idea

tomoe [18:17] 
+1

Ivan Kelly [18:17] 
yup, sounds good to me

Sandro Mathys [18:17] 
Figure it can't hurt, even if it's a bit repetitive :simple_smile:

Sandro Mathys [18:18]
Alright, seems everyone is in favor of this :smile:

micucci [18:18] 
In terms of listing them all out, in a perfect world, it shouldn't be necessary to be exhaustive...

micucci [18:18]
Just "don't be a jerk" kind of thing. :simple_smile:

Sandro Mathys [18:18] 
Yea, in a perfect world... :simple_smile:

Jaume Devesa [18:19] 
We can add it as the TL;DR version in the beggining of the document :simple_smile:

Brandon Berg [18:19] 
Apologies if this is a stupid question, but what does it actually mean to have a code of conduct, in practical terms? How is it enforced, and what are the consequences of breaking it?

micucci [18:20] 
I would assume one possible ramification could be removal from the list/group in question...

Ivan Kelly [18:21] 
jerk is already a quite gendered term for example.

JF [18:21] 
I dislike the “don’t be a jerk” statement, too generic

Sandro Mathys [18:22] 
Well, usually the first step is trying to talk to the person violating the CoC and hopefully they will behave better in the future. Otherwise, it would probably be up to this council to discuss measures like exclusion from the project.

Sandro Mathys [18:23]
Defining the exact process will probably be the next step, and I can draft a proposal for it :simple_smile:

Sandro Mathys [18:24]
Alright, let's move on - we can discuss some more on the list if desired :simple_smile:

Sandro Mathys [18:24]
I'll skip the rest of the action items because I didn't find the time to do my part - sorry about that :disappointed: - and everyone else's was just "done", i.e. I think no discussion needed

Sandro Mathys [18:25]
Thanks to @jf and @devvesa for their work! :simple_smile:

Sandro Mathys [18:25]
@adjohn you here to talk about StackOverflow vs dedicated askbot?

Sandro Mathys [18:26]
Figure we'll postpone that topic then :simple_smile:

Sandro Mathys [18:27]
Last one for today is "MoinMoin vs MediaWiki vs Middleman" - but I think we'll only look for first opinions here today and discuss it some more later or on the mailing list

Sandro Mathys [18:27]
So our current wiki at http://wiki.midonet.org/ is a MoinMoin

Sandro Mathys [18:27]
But to be honest, looking at it, it's very obvious that no-one is comfortable with MoinMoin.

Sandro Mathys [18:28]
Not sure whether people are generally unused to wikis, or just MoinMoin but I tend towards the latter.

Sandro Mathys [18:29]
So MediaWiki as probably the most popular wiki nowadays has been brought up as an alternative.

yantarou [18:29] 
I never heard of Middleman, so no idea about that. MediaWiki is probably well know to many people because it's used by Wikipedia.

Sandro Mathys [18:29] 
OpenStack is using MediaWiki as well, so that might be a reason for that as well

Duarte Nunes [18:29] 
that sounds too much like midolman

Sandro Mathys [18:30] 
MediaWiki: https://www.mediawiki.org/wiki/MediaWiki

Jaume Devesa [18:30] 
Me neither. Is that one? https://middlemanapp.com/

Sandro Mathys [18:30] 
Middleman: ^

Sandro Mathys [18:30]
yes, @devvesa was quicker :simple_smile:

Sandro Mathys [18:30]
Middleman is NOT a wiki

Jaume Devesa [18:30] 
Looks cool. Which makes me be skeptical :smile:

Sandro Mathys [18:31] 
It's a simple framework which generates static pages. (edited)

Jaume Devesa [18:31] 
I makes me image UI + Ruby guys coding it in a San Francisco Starbucks

micucci [18:31] 
I used MediaWiki at Roguewave and it worked great for us there

Jaume Devesa [18:31] 
So, Middleman is some kind of Jekyll?

micucci [18:31] 
it was easy and straightforward enough, I thought

Sandro Mathys [18:32] 
Now, some projects use it as a wiki nevertheless - leveraging git (and the editor in GitHub)

Sandro Mathys [18:32]
so it might be good for developers I guess, but probably less so for other users.

Jaume Devesa [18:32] 
Agree.

Sandro Mathys [18:32] 
And yes, Jekyll is similar (but for static blogging, right?)

Jaume Devesa [18:32] 
Yes. Jekyll is much focused for blogs (edited)

Jaume Devesa [18:33]
+1 MediaWiki

Sandro Mathys [18:33] 
Personally, I would probably try to turn our homepage (http://www.midonet.org) into a Middleman powered site but use MediaWiki for the wiki

Galo [18:33] 
what problem are we trying to fix?

Sandro Mathys [18:34] 
+1 to @micucci, I also think it's very easy to use and actually much more intuitive than Moinmoin

Sandro Mathys [18:34]
I've actually used both MoinMoin and MediaWiki before and MoinMoin needed more gardening and was always kind of a pain in the ass to use (edited)

Sandro Mathys [18:36]
@galo: Two problems I guess, 1) I think people don't like working with MoinMoin, 2) people are clearly not used to MoinMoin where I'd expect them to be more familiar with MediaWiki (be it due to OpenStack's wiki or Wikipedia & co)

Galo [18:36] 
personally, I'd go with whatever can be hosted in GH

Galo [18:36]
just to be consistent with the rest of projects, so people can do the same process for contributions

Sandro Mathys [18:37] 
code contributions you mean - clearly, we have other ways to contribute :simple_smile:

Galo [18:37] 
code, scripts, and documentation

Sandro Mathys [18:37] 
right

Galo [18:38] 
I'd personally avoid any deployment complexity (e.g., things needing databases)

Galo [18:38]
as this will need to be maintained by someone who is likely busy (edited)

Sandro Mathys [18:38] 
that's a good point (that person likely being me, I like that point very much :wink: )

Galo [18:39] 
GH seems good enough for me

Sandro Mathys [18:39] 
But we also have to think about non-developer contributors - is GH an obstacle to them?

Sandro Mathys [18:40]
But maybe we're enough of a technical community so anyone is familiar enough with it

Galo [18:40] 
well I think everyone likely to contribute is likely sufficiently technical to manage with GH

Galo [18:40]
either via web editor, or manually

Sandro Mathys [18:40] 
Also, not sure how intuitive Middleman really is - unfortunately, I haven't had the time to look at it in detail

Galo [18:41] 
IMO, I'd go with https://help.github.com/articles/about-github-wikis/
Just as writing good code and great tests are important, excellentdocumentation helps others use and extend your project.Every GitHub repository comes equipped with a section for hosting do…

Sandro Mathys [18:42] 
That's a fair suggestion as well, didn't even know about that :simple_smile:

Jaume Devesa [18:42] 
To me, the wiki and project documentation are different things

Jaume Devesa [18:43]
wiki should be more community-helper and tutorial and useful information, I am agree of having project documentation in GitHub

Sandro Mathys [18:43] 
Is there anyone opposed to moving away from MoinMoin, though? If not, I'd try to compare MediaWiki, MiddleMan and GitHub Wikis a bit more detailed and come back with an overview (and maybe demos) :simple_smile:

Galo [18:43] 
I thought we were talking about the community wiki, not project documentation

Galo [18:43]
I'm -1 on doing changes without a clear goal, specially if they imply maintenance

Jaume Devesa [18:43] 
yes. this is why I got confused

Jaume Devesa [18:44]
do you think community wiki should be in github too?

Galo [18:44] 
personally, yes

Sandro Mathys [18:44] 
@galo: pretty sure MoinMoin requires maintenance as well :simple_smile:

Galo [18:44] 
yes, but it's already in place, and controlled

Galo [18:45]
the only reason we have so far seems to be "the other one is nicer"

Galo [18:45]
anyway, that's my 2c, don't want to hijack this :simple_smile:

Jaume Devesa [18:45] 
Not a strong opinion either. But I do not like MoinMoin.

Sandro Mathys [18:46] 
Alright, seems we are very far away from any consensus - let's move this to the list, I'll start a thread or two. One on whether or not to keep MoinMoin and if we decide against it, one on the possible alternatives.

Jaume Devesa [18:46] 
That's for sure

Sandro Mathys [18:46] 
sound good? :simple_smile:

Galo [18:46] 
k

Jaume Devesa [18:46] 
:+1:

Sandro Mathys [18:47] 
I'll be at CloudOpen Japan most of this week, so I won't be able to do all my todos before the next meeting - but I'll keep track of them and make sure they're dealt with in reasonable time

Sandro Mathys [18:48]
With that, we're at the end of today's agenda. Time to open the floor - anyone want to discuss something?

Sandro Mathys [18:49]
If not, we'll end our meeting a bit earlier today :simple_smile:

yantarou [18:49] 
ok. thanks @red

tomoe [18:50] 
Thanks @red

Sandro Mathys [18:50] 
Alright, meeting adjourned - see you next week at 16:00 UTC

Sandro Mathys [18:50]
I'll send out summary / log and announcement / agenda of the next meeting "soon" :simple_smile:

micucci [18:50] 
Thanks!

Sandro Mathys [18:50] 
Thanks everyone for joining us today!

Jaume Devesa [18:51] 
Thanks @red

tomoe [18:51] 
have a good day everyone!
```