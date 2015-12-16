## 2015-06-30
```
yamamoto [4:03 PM]  hi

ryu [4:03 PM]  yes

ryu [4:03 PM] hello all

galo [4:04 PM]  hello

ryu [4:05 PM]  let's get started

ryu [4:05 PM]  set the channel topic: kilo support

ryu [4:06 PM]  Just an update on the Kilo plugin:  the plugin itself seems ok but the integration needs a bit more work as we found several bugs while manually testing

ryu [4:07 PM] I have created JIRA issues to track them:  MNA-588, MNA-587, MNA-589, MNP-162, MNA-590, MNA-586, MNA-585

ryu [4:07 PM] yes there are many but one fix is already on its way

galo [4:07 PM]  can those be covered with regression tests?

ryu [4:07 PM]  and another as well

ryu [4:07 PM] @galo: yes we need to expand the current tempest tests to cover these

galo [4:08 PM]  nice

ryu [4:08 PM]  i think one thing it proved is that the tempest coverage is fairly weak

ryu [4:08 PM] but at least for those that we found, we will create additional tests to avoid regression

galo [4:09 PM]  yep, I think that's a good approach

ryu [4:09 PM]  so kilo is on its way but after all the tests pass.  Next topic

ryu [4:09 PM]  set the channel topic: ML2

ryu [4:10 PM]  Converting our plugin to ML2.  Nothing new to update though it is almost certain that this will get started later this week or next week

ryu [4:11 PM] this will be for both liberty and kilo, and we have to figure out how we will handle ML2 version of Kilo to coexist with the monolithic version

ryu [4:11 PM] but let's focus on liberty first

ryu [4:11 PM] for that one

ryu [4:12 PM]  set the channel topic: Tap-as-a-Service

ryu [4:13 PM]  TaaS work has started but so far only on the midonet side

ryu [4:13 PM] @tfukushima: is taking on this task in the agent side

ryu [4:14 PM] I'm hoping that we get started in the integration side next week, but we shall see

ryu [4:15 PM] @tfukushima: are you around?

yamamoto [4:16 PM]  "agent side" means what agent?

ryu [4:16 PM]  could you give a quick update?

ryu [4:16 PM] midolman agent

ryu [4:16 PM] we are defining a new rule type called 'mirror'

yamamoto [4:16 PM]  then what's "midonet side"?

ryu [4:16 PM]  anything midonet (including midolman)

ryu [4:17 PM] not neutron

yamamoto [4:17 PM]  i got it thank you

ryu [4:18 PM]  np, @tfukushima you can update us next week since i know you just got started

ryu [4:18 PM]  set the channel topic: port security

ryu [4:19 PM]  port security is not yet merged but @joe is going to re-submit whenever he frees up.  he just needs to rebase

tfukushima [4:19 PM]  Hi, I started working on adding a new "Mirror" rule to protobuf, the cluster, Midolman model and the REST API model.

ryu [4:19 PM]  set the channel topic: distributed metadata

ryu [4:20 PM]  @tfukushima: cool thanks for the update

ryu [4:20 PM] @yamamoto: i know that you've made some progress on finalizing the design

ryu [4:20 PM] could you share the current status?

yamamoto [4:21 PM]  there are multiple altenatives suggested

yamamoto [4:21 PM] we need to decide which way to go

ryu [4:21 PM]  https://review.gerrithub.io/#/c/215904/  for those that are not familiar, this is where the discussion is taking place

yamamoto [4:22 PM]  implementation-wise, i wrote a skeleton proxy.

ryu [4:22 PM]  nice!

ryu [4:23 PM] I think the ideas that are thrown out all seem to work functionally, but need to commit to one to go forward.  Let's do that after the meeting

yamamoto [4:23 PM]  sure

ryu [4:24 PM]  set the channel topic: keystone v3 support

ryu [4:24 PM]  lastly, one thing that came up recently that we should really get started on, is the integration with keystone v3

ryu [4:25 PM] this involves mostly handling the new data models of v3

ryu [4:25 PM] in midonet API

ryu [4:26 PM] ok that is all I have for this week.  Next week @toni will lead more discussion on the container integration.

ryu [4:26 PM] anything anyone would like to add?

galo [4:26 PM]  nope

ryu [4:27 PM]  great, thanks everyone!

ryu [4:27 PM]4:27 have a good day
```