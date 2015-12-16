## 2015-05-12
### Outcome
* The proposal for the CommunityCouncil was accepted.
* The proposal for the MeetingGuidelines was accepted. But it was then agreed that it should be complemented to allow the meeting chair to postpone ongoing discussions or move them to the mailing list, if the chair thinks an agreement can't be reached at this time or not within a reasonable time frame.
* The preliminary proposal for the CodeOfConduct was modified during the meeting after concerns with the wording have been voiced, and then accepted.
* Instead of writing a full-fledged CodeOfConduct ourselves, it was acknowledged that other open source projects did a great job in writing theirs and it was decided we should copy one of theirs instead of re-inventing the wheel. Discussion on which one to adopt is to be commenced on the mailing list.
* Proposal to create a Planet to aggregate blogs relevant to MidoNet was accepted.
  * Questions on the future purpose of [MidoNet Blog](http://blog.midonet.org) were brought up, but discussion was postponed.
* During the open floor, concerns regarding the [Quickstart](http://midonet.org/#quickstart) section on the project's homepage were raised but discussion was moved to the mailing list.
* All other agenda items were postponed to the next meeting.

### Action Items
* Sandro Mathys to complement the MeetingGuidelines as outlined above and bring it up for voting again.
* Sandro Mathys to start discussion on which CodeOfConduct to adopt on the mailing list.
* Sandro Mathys to draft a guidelines for future [MidoNet Blog](http://blog.midonet.org) purpose / usage.
* Sandro Mathys to set up Planet MidoNet.
* Jaume Devesa to start discussion on the Quickstart section on the mailing list.## Outcome
* The proposal for the MeetingGuidelines with the additions discussed in the previous meeting was accepted.
* The Quickstart section on the [homepage](http://www.midonet.org) to feature a "puppet all-in-one"-based guide instead of the deprecated MidoStack.
* Instead of including upstream release status monitoring in the community council meetings, regular development meetings will be scheduled where this can take place.
* Instead of 5 priority levels for bugs in Jira, only 3 levels will be used in the future. These are 1) critical, 2) major and 3) minor. "Critical" bugs require immediate attention (NOW), "major" bugs require urgent attention (ASAP), "minor" bugs require best effort attention. Current "blocker" bugs will be changed to "critical", "trivial" to "minor".
* Community work items / initiatives to keep being tracked through the mailing list and the wiki instead of a heavier process such as Jira.

## 2015-05-26
### Action Items
* Sandro Mathys to continue discussion on which CodeOfConduct to adopt on the mailing list.
* Sandro Mathys to draft guidelines for future MidoNet Blog purpose / usage.
* Sandro Mathys to continue to set up Planet MidoNet.
* Jaume Devesa to replace the Quickstart section with a "puppet all-in-one"-based guide.
* Sandro Mathys to schedule regular developer meetings, either weekly or bi-weekly.
* JF to send a heads-up note to the mailing list regarding changing bug priority levels.
* JF to remind developers about tagging Jira issues as "low-hanging fruit" on the mailing list.

## Misc
* Jaume Devesa remarked, that only a few can currently contribute to the [homepage](http://www.midonet.org). Toni Segura and Sandro Mathys agreed it should be open for everyone to send pull requests. Adam Johnson fixed this soon after the meeting.
* Toni Segura was suggesting tracking of "low-hanging fruits" (in the wiki) but JF pointed out that there's already a [label in Jira](https://midonet.atlassian.net/issues/?jql=labels%3Dlow-hanging-fruit) for this, which is linked from the HowToContribute wiki page.
## Outcome
* CodeOfConduct to be copied from [KDE](https://www.kde.org/code-of-conduct/) but to be complemented with [Twitter's](https://engineering.twitter.com/opensource/code-of-conduct) diversity statement.

## 2015-06-02
### Action Items
* Sandro Mathys still to draft guidelines for future MidoNet Blog purpose / usage.
* Sandro Mathys still to finish setting up Planet MidoNet.
* Sandro Mathys to copy KDE CoC and Twitter diversity statement to CodeOfConduct
* Sandro Mathys to poll mailing list on whether or not to migrate away from MoinMoin wiki
  * If we plan to migrate, Sandro Mathys to compile a comparison of MediaWiki, Middleman and GitHub Wiki - maybe including live demos## Outcome
* [Planet MidoNet](http://planet.midonet.org/) is finally ready (and it's design is fully responsive). Additional blogs can be added through the usual review process and the exact instructions can be found [here](http://wiki.midonet.org/PlanetMidoNet).
* The CodeOfConduct was compiled as decided in the last meeting, and approved in its final form.
* MoinMoin / wiki debate ongoing on the mailing list, will keep it running for another week.
* The all-in-one [quickstart](http://www.midonet.org/#Quickstart) has been implemented as decided in an earlier meeting, and the [all-in-one guide](http://wiki.midonet.org/MidoNet-allinone) has also been revised (mostly to be usable without Vagrant). There's not much feedback so far, but we also made sure the "Getting Help" section is not directly under the "Quickstart" section, so people should now where to ask/complain if it's not working.
* We're going to set up out own Askbot as a question-answer forum and try to integrate it with Slack (probably in a new channel). Help with this is most welcome!

## 2015-06-16
### Action Items
* Sandro Mathys still to draft guidelines for future MidoNet Blog purpose / usage.
* Sandro Mathys to continue MoinMoin / wiki discussion on the mailing list.
* Sandro Mathys to look into alternatives to MoinMoin (e.g. MediaWiki, Middleman, GitHub Wiki)
* Sandro Mathys to set up Askbot.## Outcome
* Sandro Mathys is still working on the Blog Usage Guidelines draft, see status here: BlogUsageGuidelines
* We're going to attempt replacing MoinMoin with the [GitHub Wiki of the midonet/midonet repo](https://github.com/midonet/midonet/wiki)
* Toni Segura still working on setting up Askbot to replace Stack Exchange
* Reminder: [OpenStack Summit Tokyo CFP](https://www.openstack.org/summit/tokyo-2015/call-for-speakers/) ending July 15
* We'll design new t-shirts to give away at OpenStack Summit Tokyo, send ideas to [Sandro Mathys](https://github.com/red-trela)
* Heads-up from JF Joly: MidoNet release versioning will change from YYYY.MM to X.Y.Z, i.e. from date-based versions to [semantic versions](http://semver.org/) so 2015.09 will be released as 5.0.0 instead. This will require changes in many places (e.g. packaging, Puppet manifests, etc) and careful testing.

## 2015-07-07
### Action Items
* Sandro Mathys still to draft guidelines for future MidoNet Blog purpose / usage
* Sandro Mathys to migrate wiki to GitHub wikis, Adam Johnson to help
* Toni Segura to set up Askbot.
* Sandro Mathys to start a t-shirt design contest for OpenStack Summit Tokyo give aways
* JF Joly to send an email to the dev mailing list to start monthly (patch) release meetings## Outcome
* Adam Johnson started the MoinMoin to [GitHub Wiki](https://github.com/midonet/midonet/wiki) migration
* Toni Segura still working on setting up Askbot to replace Stack Exchange
* Ideas for the new community t-shirts' design or a design contest wanted, send to [[mailing list|Communication#general]] or [Sandro Mathys](https://github.com/red-trela)
* [[MidoNet 2015.06|MidoNet-2015.06-Release-Notes]] has been released!
* Reminder: [OpenStack Summit Tokyo CFP](https://www.openstack.org/summit/tokyo-2015/call-for-speakers/) ending July 15 at 23:59 PDT
* Sandro Mathys presented the BlogUsageGuidelines draft, which was voted on and put into effect
* Reminder: Things that can't go to [The MidoNet Blog](http://blog.midonet.org) under these guidelines, can still to to PlanetMidoNet
* Lazy Consensus decision making was proposed by Sandro Mathys, based on Fedora Project governance policies which say: _Many of our decisions can be made through "lazy consensus". Under this model, an intended action is announced on the mailing list, discussed, and if there is no controversy or dissenting views with a few days, simply done._ After some discussion of the idea,  "a few days" was defined as "10 days (240h) from the time the mail was sent" and then accepted as such.

## 2015-07-14
### Action Items
* Sandro Mathys to migrate wiki to GitHub wikis, Adam Johnson to help
* Toni Segura to set up Askbot.
* Sandro Mathys to start a t-shirt design contest for OpenStack Summit Tokyo give aways
* JF Joly to send an email to the dev mailing list to start monthly (patch) release meetings
* JF Joly to blog about the MidoNet 2015.06 release
* Sandro Mathys to document Lazy Consensus Decision Making somewhere## Outcome
* The wiki migrations to https://github.com/midonet/midonet/wiki has been finished
* http://wiki.midonet.org is now forwarding to the new wiki. The redirect is page-aware, so if someone tries to access a specific page on the old wiki, the redirect should point to the correct new place for the same content. Still, all links should be updated for the new wiki at this point.
* Ask MidoNet has now been set up and can be found at https://ask.midonet.org/ - please seed it with common questions and such before we promote it, so it doesn't look so empty. Note, that questions will still be welcome on the mailing lists and Slack.
* The MidoNet 2015.06/.1 release has now also been announced on the blog: http://blog.midonet.org/midonet-2015-06-release/
* The proposed move from Slack (back) to IRC was met with general agreement by everyone present. Among other things, it would make working with other projects and attracting developers from related projects much easier. However, such a major decision will also need to be discussed on the mailing list.
* MidoNet Online Meetups will resume soon, with talks from JF Joly and Toni Segura being scheduled soon. Time to recommend http://www.meetup.com/Online-MidoNet-Meetup/ to people interested in MidoNet! Proposals for additional talks (form, audience and level are up to the speaker) are always welcome.
* A new [Governance] overview page was introduced, and that's also where the lazy consensus decision making rule, that has been put into effect at the last meeting, has been documented.
* Unfortunately, we don't have a list of talk proposals for the OpenStack Summit Tokyo about OSS MidoNet, but Midokura compiled a list with all MidoNet (both community and enterprise) talks here: http://blog.midokura.com/2015/07/voting-now-open-openstack-summit-tokyo/

## 2015-07-28
### Action Items
* JF Joly still to send an email to the dev mailing list to start monthly (patch) release meetings
* Sandro Mathys to make sure Ask MidoNet is seeded
* Jaume Devesa to send an email to the mailing list to discuss the move from Slack to IRC.