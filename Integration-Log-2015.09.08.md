## 2015-09-08
```
ryu 6:59 AM set the channel topic: integration meeting
ryu 6:59 AM @here: hi all
tomoe 7:00 AM hello
aojeam 7:00 AM hi
ryu 7:01 AM let's get the meeting started.  Let's go over the current blueprint and bug status!
blueprints:  https://blueprints.launchpad.net/networking-midonet
let's focus on those that are targeted for Liberty
and see where we are with these
ryu 7:03 AM set the channel topic: devstack clean up for liberty
ryu 7:03 AM https://blueprints.launchpad.net/networking-midonet
https://blueprints.launchpad.net/networking-midonet/+spec/clean-up-devstack-plugin
Clean up devstack's plugin.sh file by decoupling it from the neutron_legacy script of devstack.
we have a blueprint dedicated to fix all the issues that we have with devstack and to prepare for the liberty release
currently we are having issues at the gate as there have recently been changes to Neutron that seemed to break our unit tests
there have been several contributing factors
including changes in neutron that seemed to have broken our unit tests
but there is also another which is the recent change in midonet itself, where the 'v1' architecture code has started getting removed from the master branch
more precisely, the 'midonet-api sub-project has been practically removed, becuase now REST API is served directly from the midonet-cluster sub-project
as a consequence of this, devstack had to be adjusted, so that neutron points to the correct API port, and to start the correct servcies
@yamamoto: has been working on stabilizing the gate and i have also submitted patches to adjust devstack to midonet v2 architecture
this work is still ongoing so i will keep this blueprint open until we get these patches merged
so if anyone is using devstack and seeing errors when running against the master branch of midonet, you may want to get these patches
fixing the gate is the highest priority right now
https://blueprints.launchpad.net/networking-midonet/+spec/midonet-devstackgaterc
To be able to configure devstack gate settings from network-midonet, add devstackgaterc file. This file will be sourced from the jenkins midonet project config file of the openstack infra project.
related, we now got the patch that allows us to configure the tests to run within the networking-midonet project
i will close this blueprint
any comments on the gate/devstack issues?
ryu 7:15 AM set the channel topic: fwaas
ryu 7:15 AM https://blueprints.launchpad.net/networking-midonet/+spec/midonet-fwaas
Implement FWaaS as a plugin in an agent-less way. Also include router insertion extension.
FWaaS support is planned to be included in Liberty.  This requires that midonet supports FWaaS as well.  The patches for the midonet side are still in review, but expected to go in for the 2015.09 release, which is at the end of this month.
there is no update on the plugin side but once the midonet side provides the support, we will try to get the patches in the plugin side in
ryu 7:20 AM set the channel topic: tap-as-a-service
ryu 7:20 AM https://blueprints.launchpad.net/networking-midonet/+spec/midonet-tap-as-a-service
Implement Tap-as-a-Service in MidoNet. https://launchpad.net/tap-as-a-service
the port mirroring feature is merged in midonet, both the agent and the API.  it's missing some tests but they will be submitted soon
no work is done in the neutron side, but i am still hopeful that we can get this in for Liberty
so as it stands now, midonet 2015.09 release will have the port mirroring capability, and the remaining work is to implement the tap-as-a-service driver to integrate with neutron
ryu 7:23 AM set the channel topic: distributed metadata service
ryu 7:24 AM @yamamoto: could you give us a quick update on the metadata service?  This is the last remaining feature that we intend to have it made available for midonet 2015.09
yamamoto 7:24 AM no major changes since the last meeting
patches are still waiting for review
networking-midonet patches are blocked by gate failure you mentioned
i hope midonet-side will be merged soon
ryu 7:26 AM ok thanks, since the midonet release is coming up soon, we should get those merged soon.  I'll also ping the reviewers
let's go over the high priority bugs:  https://bugs.launchpad.net/networking-midonet
ryu 7:27 AM set the channel topic: bug triage
ryu 7:29 AM this one, I believe i can close: https://bugs.launchpad.net/networking-midonet/+bug/1458871  (probably forgot to do so after the last meeting)
according to http://logs.openstack.org/06/184306/1/check/check-tempest-dsvm-networking-midonet/f2d8631/logs/localrc.txt.gz, it doesn't have Q_PLUGIN=midonet. it means the default plugin (ml2) is being used until it's overwritten by midonet's devstack/settings. currently it happens to work because has_neutron_plugin_security_group for ml2 and midonet are identical. note: has_neutron_plugin_security_group is used earlier than "source" phase. i think at least two things need to be fixed: - C...
yamamoto 7:29 AM yes it can be closed
ryu 7:30 AM ok done
https://bugs.launchpad.net/networking-midonet/+bug/1475860  this one, we have not been able to reproduce.
Not sure if related to MNP-176 but appeared just after this issue in the neutron logs. It's an ERROR in the logs so, if it's not a real problem from the functional side, it should be downgraded to WARNING. 2015-07-08 12:12:08.989 7170 ERROR neutron.api.v2.resource [req-deb483c4-86bb-43f5-8cf3-05be240093d6 None] create failed 2015-07-08 12:12:08.989 7170 TRACE neutron.api.v2.resource Traceback (most recent call last): 2015-07-08 12:12:08.989 7170 TRACE neutron.api.v2.resource File "/usr/lib...
it was originally filed in JIRA a while back, and since it has not been a problem, I am going to close this
i believe this bug was already fixed in Juno, but the bug was filed when a juno package that did not have hte fix wa used
we have been running juno for a while without seeing this
yamamoto 7:31 AM it it from a tempest run?
ryu 7:32 AM yes, it failed and then a fix was made
then some time later this test failed in a reported environment
but not since, and i believe that environment did not contain the aforementoined patch
well that is only my guess
@tomoe: do you know if we have ran juno tempest tests? (edited)
or plan to soon?
yamamoto 7:34 AM i think i've seen the error ('None' is not in ['IPv4', 'IPv6']) with non-midonet environment.  i thought it was normal.
ryu 7:35 AM oh as in this is an error from the negative test
ok good point, i will verify it
there was an issue with incompatible ethertype submitted (numerical vs string) before
which I was assuming was the cause but reading more carefully, i think you're right that it's a different issue (or non-issue)
https://bugs.launchpad.net/networking-midonet/+bug/1482080
In devstack settings file for stable/kilo, the midonet branch should be pointing to 'staging/v2015.06' instead of master for tempest tests since the master midonet code will soon become incompatible.
this can be included in part of the devstack clean-up
yamamoto 7:39 AM is it about v1 removal?
https://review.openstack.org/#/c/220887/
ryu 7:40 AM @yamamoto: it was meant to include that and also pinning the plugin to the released midonet.  Thanks for that patch.  Let's use the patch for this ticket
yamamoto 7:41 AM is staging is better than stable?
ryu 7:42 AM good question, it's hard to say.  Staging gets bug fix backports, and stable gets these only if new midonet is released (if at all)
stable is created from staging
i think stable is fine
let's keep it that way
it's what users use
https://bugs.launchpad.net/networking-midonet/+bug/1475861  I'm going to change this to a blueprint.  Keystone v3 support is a new feature not a bug.
Error seen in the Red Hat dashboard after enabling keystone v3 in horizon: it appears that Horizon is making a call: get_version_from_service(service) and it's trying to parse the endpoints of the service, and at least for the midonet service the array of endpoints is empty and that throws an error: IndexError: list index out of range Extract from the request: ```Environment: Request Method: GET Request URL: http://1.2.3.4/dashboard/admin/info/ Django Version: 1.6.5 Python Version: 2.7.5...
https://bugs.launchpad.net/networking-midonet/+bug/1475862
This is not a blocker, but we should definitely look at it. The test setUpClass (tempest.api.network.admin.test_lbaas_agent_scheduler LBaaSAgentSchedulerTestJSON) FAIL fails because our plugin reports the following supported extensions: root@jenkins-centos7-kilo-controller ~(keystone_admin)$ neutron ext-list +-----------------------+---------------------------------+ | alias | name | +----------------------...
i have not had chance to verify this, but will do so soon
but I believe this is already fixed as noted in the comment
we should already be skipping this test as tempest tests are passing
https://bugs.launchpad.net/networking-midonet/+bug/1477377 this is alos fixed, but I will update with more detailed description and close it
for the latest version of devmido, neutron importer is turned off by default.
https://bugs.launchpad.net/networking-midonet/+bug/1490852
this bug tracks the status of decomposition phase2 for midonet plugin
i'm going to set this to 'high' priority
thanks @yamamoto for the patch and looks like it's close to getting merged
yamamoto 7:54 AM i tend to think it low-priority
ryu 7:54 AM for networking-midonet?
yamamoto 7:55 AM real bugs are more important
ryu 7:56 AM ok
one question, after the neutron patch is merged
is that going to break networking-midonet at all?
well maybe this should have been a blueprint instead
as it's not technically a bug
yamamoto 7:58 AM i think Q_PLUGIN_CLASS need to be updated for v1
ryu 7:58 AM will set it to low for now
we can revisit in the next meeting how it looks by then, whether we need to give urgent attention
yamamoto 7:59 AM decomposition status for each vendors are usually tracked by bug
ryu 7:59 AM i see, and they are typically set to 'low' priority?
i don't quite understand why this is considered a bug but if that's how it is in neutron, so be it
yamamoto 7:59 AM no idea about priority
ryu 8:00 AM low is 'fix when convenient' so my assumption here is that it doesn't really need to be fixed for liberty
for it to keep working
yamamoto 8:01 AM my understanding is hard deadline is M
ryu 8:01 AM ok we'll keep them as is then
https://bugs.launchpad.net/networking-midonet/+bug/1490921
Neutron change Ia4cad678e6c722ca05821dbdbf05d61523246a86 broke the tests.
https://review.openstack.org/#/c/219216/  looks like we have several test failures
any idea on the cause?
yamamoto 8:03 AM i put a gerrit link on the bug
https://review.openstack.org/#/c/219216/
ryu 8:04 AM ah this one:  https://bugs.launchpad.net/neutron/+bug/1490917
change I5a78d7f32e8ca912016978105221d5f34618af19 broke plugins which calls create_router with a surrounding transaction. eg. networking-midonet.
yamamoto 8:04 AM neutron introduced a new way to manage providers recently
ryu 8:05 AM ok thanks for fixing these
yamamoto 8:05 AM isn't the commit message of the proposed fix clear enough?
if so please vote -1
i'm not sure how 1490917 should be fixed yet
i'll ping armax later
ryu 8:06 AM i was referring to the 1490917 bug not the lbaas test failures
then i found that you added a link in one of the review comments
the lbaas provider issue was never unclear
so it all makes sense now, thanks
ok we should end the meeting as we are over the time limit as usual.  Thanks for your participations! 
ryu 6:59 AM set the channel topic: integration meeting
ryu 6:59 AM @here: hi all
tomoe 7:00 AM hello
aojeam 7:00 AM hi
ryu 7:01 AM let's get the meeting started.  Let's go over the current blueprint and bug status!
blueprints:  https://blueprints.launchpad.net/networking-midonet
let's focus on those that are targeted for Liberty
and see where we are with these
ryu 7:03 AM set the channel topic: devstack clean up for liberty
ryu 7:03 AM https://blueprints.launchpad.net/networking-midonet
https://blueprints.launchpad.net/networking-midonet/+spec/clean-up-devstack-plugin
Clean up devstack's plugin.sh file by decoupling it from the neutron_legacy script of devstack.
we have a blueprint dedicated to fix all the issues that we have with devstack and to prepare for the liberty release
currently we are having issues at the gate as there have recently been changes to Neutron that seemed to break our unit tests
there have been several contributing factors
including changes in neutron that seemed to have broken our unit tests
but there is also another which is the recent change in midonet itself, where the 'v1' architecture code has started getting removed from the master branch
more precisely, the 'midonet-api sub-project has been practically removed, becuase now REST API is served directly from the midonet-cluster sub-project
as a consequence of this, devstack had to be adjusted, so that neutron points to the correct API port, and to start the correct servcies
@yamamoto: has been working on stabilizing the gate and i have also submitted patches to adjust devstack to midonet v2 architecture
this work is still ongoing so i will keep this blueprint open until we get these patches merged
so if anyone is using devstack and seeing errors when running against the master branch of midonet, you may want to get these patches
fixing the gate is the highest priority right now
https://blueprints.launchpad.net/networking-midonet/+spec/midonet-devstackgaterc
To be able to configure devstack gate settings from network-midonet, add devstackgaterc file. This file will be sourced from the jenkins midonet project config file of the openstack infra project.
related, we now got the patch that allows us to configure the tests to run within the networking-midonet project
i will close this blueprint
any comments on the gate/devstack issues?
ryu 7:15 AM set the channel topic: fwaas
ryu 7:15 AM https://blueprints.launchpad.net/networking-midonet/+spec/midonet-fwaas
Implement FWaaS as a plugin in an agent-less way. Also include router insertion extension.
FWaaS support is planned to be included in Liberty.  This requires that midonet supports FWaaS as well.  The patches for the midonet side are still in review, but expected to go in for the 2015.09 release, which is at the end of this month.
there is no update on the plugin side but once the midonet side provides the support, we will try to get the patches in the plugin side in
ryu 7:20 AM set the channel topic: tap-as-a-service
ryu 7:20 AM https://blueprints.launchpad.net/networking-midonet/+spec/midonet-tap-as-a-service
Implement Tap-as-a-Service in MidoNet. https://launchpad.net/tap-as-a-service
the port mirroring feature is merged in midonet, both the agent and the API.  it's missing some tests but they will be submitted soon
no work is done in the neutron side, but i am still hopeful that we can get this in for Liberty
so as it stands now, midonet 2015.09 release will have the port mirroring capability, and the remaining work is to implement the tap-as-a-service driver to integrate with neutron
ryu 7:23 AM set the channel topic: distributed metadata service
ryu 7:24 AM @yamamoto: could you give us a quick update on the metadata service?  This is the last remaining feature that we intend to have it made available for midonet 2015.09
yamamoto 7:24 AM no major changes since the last meeting
patches are still waiting for review
networking-midonet patches are blocked by gate failure you mentioned
i hope midonet-side will be merged soon
ryu 7:26 AM ok thanks, since the midonet release is coming up soon, we should get those merged soon.  I'll also ping the reviewers
let's go over the high priority bugs:  https://bugs.launchpad.net/networking-midonet
ryu 7:27 AM set the channel topic: bug triage
ryu 7:29 AM this one, I believe i can close: https://bugs.launchpad.net/networking-midonet/+bug/1458871  (probably forgot to do so after the last meeting)
according to http://logs.openstack.org/06/184306/1/check/check-tempest-dsvm-networking-midonet/f2d8631/logs/localrc.txt.gz, it doesn't have Q_PLUGIN=midonet. it means the default plugin (ml2) is being used until it's overwritten by midonet's devstack/settings. currently it happens to work because has_neutron_plugin_security_group for ml2 and midonet are identical. note: has_neutron_plugin_security_group is used earlier than "source" phase. i think at least two things need to be fixed: - C...
yamamoto 7:29 AM yes it can be closed
ryu 7:30 AM ok done
https://bugs.launchpad.net/networking-midonet/+bug/1475860  this one, we have not been able to reproduce.
Not sure if related to MNP-176 but appeared just after this issue in the neutron logs. It's an ERROR in the logs so, if it's not a real problem from the functional side, it should be downgraded to WARNING. 2015-07-08 12:12:08.989 7170 ERROR neutron.api.v2.resource [req-deb483c4-86bb-43f5-8cf3-05be240093d6 None] create failed 2015-07-08 12:12:08.989 7170 TRACE neutron.api.v2.resource Traceback (most recent call last): 2015-07-08 12:12:08.989 7170 TRACE neutron.api.v2.resource File "/usr/lib...
it was originally filed in JIRA a while back, and since it has not been a problem, I am going to close this
i believe this bug was already fixed in Juno, but the bug was filed when a juno package that did not have hte fix wa used
we have been running juno for a while without seeing this
yamamoto 7:31 AM it it from a tempest run?
ryu 7:32 AM yes, it failed and then a fix was made
then some time later this test failed in a reported environment
but not since, and i believe that environment did not contain the aforementoined patch
well that is only my guess
@tomoe: do you know if we have ran juno tempest tests? (edited)
or plan to soon?
yamamoto 7:34 AM i think i've seen the error ('None' is not in ['IPv4', 'IPv6']) with non-midonet environment.  i thought it was normal.
ryu 7:35 AM oh as in this is an error from the negative test
ok good point, i will verify it
there was an issue with incompatible ethertype submitted (numerical vs string) before
which I was assuming was the cause but reading more carefully, i think you're right that it's a different issue (or non-issue)
https://bugs.launchpad.net/networking-midonet/+bug/1482080
In devstack settings file for stable/kilo, the midonet branch should be pointing to 'staging/v2015.06' instead of master for tempest tests since the master midonet code will soon become incompatible.
this can be included in part of the devstack clean-up
yamamoto 7:39 AM is it about v1 removal?
https://review.openstack.org/#/c/220887/
ryu 7:40 AM @yamamoto: it was meant to include that and also pinning the plugin to the released midonet.  Thanks for that patch.  Let's use the patch for this ticket
yamamoto 7:41 AM is staging is better than stable?
ryu 7:42 AM good question, it's hard to say.  Staging gets bug fix backports, and stable gets these only if new midonet is released (if at all)
stable is created from staging
i think stable is fine
let's keep it that way
it's what users use
https://bugs.launchpad.net/networking-midonet/+bug/1475861  I'm going to change this to a blueprint.  Keystone v3 support is a new feature not a bug.
Error seen in the Red Hat dashboard after enabling keystone v3 in horizon: it appears that Horizon is making a call: get_version_from_service(service) and it's trying to parse the endpoints of the service, and at least for the midonet service the array of endpoints is empty and that throws an error: IndexError: list index out of range Extract from the request: ```Environment: Request Method: GET Request URL: http://1.2.3.4/dashboard/admin/info/ Django Version: 1.6.5 Python Version: 2.7.5...
https://bugs.launchpad.net/networking-midonet/+bug/1475862
This is not a blocker, but we should definitely look at it. The test setUpClass (tempest.api.network.admin.test_lbaas_agent_scheduler LBaaSAgentSchedulerTestJSON) FAIL fails because our plugin reports the following supported extensions: root@jenkins-centos7-kilo-controller ~(keystone_admin)$ neutron ext-list +-----------------------+---------------------------------+ | alias | name | +----------------------...
i have not had chance to verify this, but will do so soon
but I believe this is already fixed as noted in the comment
we should already be skipping this test as tempest tests are passing
https://bugs.launchpad.net/networking-midonet/+bug/1477377 this is alos fixed, but I will update with more detailed description and close it
for the latest version of devmido, neutron importer is turned off by default.
https://bugs.launchpad.net/networking-midonet/+bug/1490852
this bug tracks the status of decomposition phase2 for midonet plugin
i'm going to set this to 'high' priority
thanks @yamamoto for the patch and looks like it's close to getting merged
yamamoto 7:54 AM i tend to think it low-priority
ryu 7:54 AM for networking-midonet?
yamamoto 7:55 AM real bugs are more important
ryu 7:56 AM ok
one question, after the neutron patch is merged
is that going to break networking-midonet at all?
well maybe this should have been a blueprint instead
as it's not technically a bug
yamamoto 7:58 AM i think Q_PLUGIN_CLASS need to be updated for v1
ryu 7:58 AM will set it to low for now
we can revisit in the next meeting how it looks by then, whether we need to give urgent attention
yamamoto 7:59 AM decomposition status for each vendors are usually tracked by bug
ryu 7:59 AM i see, and they are typically set to 'low' priority?
i don't quite understand why this is considered a bug but if that's how it is in neutron, so be it
yamamoto 7:59 AM no idea about priority
ryu 8:00 AM low is 'fix when convenient' so my assumption here is that it doesn't really need to be fixed for liberty
for it to keep working
yamamoto 8:01 AM my understanding is hard deadline is M
ryu 8:01 AM ok we'll keep them as is then
https://bugs.launchpad.net/networking-midonet/+bug/1490921
Neutron change Ia4cad678e6c722ca05821dbdbf05d61523246a86 broke the tests.
https://review.openstack.org/#/c/219216/  looks like we have several test failures
any idea on the cause?
yamamoto 8:03 AM i put a gerrit link on the bug
https://review.openstack.org/#/c/219216/
ryu 8:04 AM ah this one:  https://bugs.launchpad.net/neutron/+bug/1490917
change I5a78d7f32e8ca912016978105221d5f34618af19 broke plugins which calls create_router with a surrounding transaction. eg. networking-midonet.
yamamoto 8:04 AM neutron introduced a new way to manage providers recently
ryu 8:05 AM ok thanks for fixing these
yamamoto 8:05 AM isn't the commit message of the proposed fix clear enough?
if so please vote -1
i'm not sure how 1490917 should be fixed yet
i'll ping armax later
ryu 8:06 AM i was referring to the 1490917 bug not the lbaas test failures
then i found that you added a link in one of the review comments
the lbaas provider issue was never unclear
so it all makes sense now, thanks
ok we should end the meeting as we are over the time limit as usual.  Thanks for your participations! 
ryu 6:59 AM set the channel topic: integration meeting
ryu 6:59 AM @here: hi all
tomoe 7:00 AM hello
aojeam 7:00 AM hi
ryu 7:01 AM let's get the meeting started.  Let's go over the current blueprint and bug status!
blueprints:  https://blueprints.launchpad.net/networking-midonet
let's focus on those that are targeted for Liberty
and see where we are with these
ryu 7:03 AM set the channel topic: devstack clean up for liberty
ryu 7:03 AM https://blueprints.launchpad.net/networking-midonet
https://blueprints.launchpad.net/networking-midonet/+spec/clean-up-devstack-plugin
Clean up devstack's plugin.sh file by decoupling it from the neutron_legacy script of devstack.
we have a blueprint dedicated to fix all the issues that we have with devstack and to prepare for the liberty release
currently we are having issues at the gate as there have recently been changes to Neutron that seemed to break our unit tests
there have been several contributing factors
including changes in neutron that seemed to have broken our unit tests
but there is also another which is the recent change in midonet itself, where the 'v1' architecture code has started getting removed from the master branch
more precisely, the 'midonet-api sub-project has been practically removed, becuase now REST API is served directly from the midonet-cluster sub-project
as a consequence of this, devstack had to be adjusted, so that neutron points to the correct API port, and to start the correct servcies
@yamamoto: has been working on stabilizing the gate and i have also submitted patches to adjust devstack to midonet v2 architecture
this work is still ongoing so i will keep this blueprint open until we get these patches merged
so if anyone is using devstack and seeing errors when running against the master branch of midonet, you may want to get these patches
fixing the gate is the highest priority right now
https://blueprints.launchpad.net/networking-midonet/+spec/midonet-devstackgaterc
To be able to configure devstack gate settings from network-midonet, add devstackgaterc file. This file will be sourced from the jenkins midonet project config file of the openstack infra project.
related, we now got the patch that allows us to configure the tests to run within the networking-midonet project
i will close this blueprint
any comments on the gate/devstack issues?
ryu 7:15 AM set the channel topic: fwaas
ryu 7:15 AM https://blueprints.launchpad.net/networking-midonet/+spec/midonet-fwaas
Implement FWaaS as a plugin in an agent-less way. Also include router insertion extension.
FWaaS support is planned to be included in Liberty.  This requires that midonet supports FWaaS as well.  The patches for the midonet side are still in review, but expected to go in for the 2015.09 release, which is at the end of this month.
there is no update on the plugin side but once the midonet side provides the support, we will try to get the patches in the plugin side in
ryu 7:20 AM set the channel topic: tap-as-a-service
ryu 7:20 AM https://blueprints.launchpad.net/networking-midonet/+spec/midonet-tap-as-a-service
Implement Tap-as-a-Service in MidoNet. https://launchpad.net/tap-as-a-service
the port mirroring feature is merged in midonet, both the agent and the API.  it's missing some tests but they will be submitted soon
no work is done in the neutron side, but i am still hopeful that we can get this in for Liberty
so as it stands now, midonet 2015.09 release will have the port mirroring capability, and the remaining work is to implement the tap-as-a-service driver to integrate with neutron
ryu 7:23 AM set the channel topic: distributed metadata service
ryu 7:24 AM @yamamoto: could you give us a quick update on the metadata service?  This is the last remaining feature that we intend to have it made available for midonet 2015.09
yamamoto 7:24 AM no major changes since the last meeting
patches are still waiting for review
networking-midonet patches are blocked by gate failure you mentioned
i hope midonet-side will be merged soon
ryu 7:26 AM ok thanks, since the midonet release is coming up soon, we should get those merged soon.  I'll also ping the reviewers
let's go over the high priority bugs:  https://bugs.launchpad.net/networking-midonet
ryu 7:27 AM set the channel topic: bug triage
ryu 7:29 AM this one, I believe i can close: https://bugs.launchpad.net/networking-midonet/+bug/1458871  (probably forgot to do so after the last meeting)
according to http://logs.openstack.org/06/184306/1/check/check-tempest-dsvm-networking-midonet/f2d8631/logs/localrc.txt.gz, it doesn't have Q_PLUGIN=midonet. it means the default plugin (ml2) is being used until it's overwritten by midonet's devstack/settings. currently it happens to work because has_neutron_plugin_security_group for ml2 and midonet are identical. note: has_neutron_plugin_security_group is used earlier than "source" phase. i think at least two things need to be fixed: - C...
yamamoto 7:29 AM yes it can be closed
ryu 7:30 AM ok done
https://bugs.launchpad.net/networking-midonet/+bug/1475860  this one, we have not been able to reproduce.
Not sure if related to MNP-176 but appeared just after this issue in the neutron logs. It's an ERROR in the logs so, if it's not a real problem from the functional side, it should be downgraded to WARNING. 2015-07-08 12:12:08.989 7170 ERROR neutron.api.v2.resource [req-deb483c4-86bb-43f5-8cf3-05be240093d6 None] create failed 2015-07-08 12:12:08.989 7170 TRACE neutron.api.v2.resource Traceback (most recent call last): 2015-07-08 12:12:08.989 7170 TRACE neutron.api.v2.resource File "/usr/lib...
it was originally filed in JIRA a while back, and since it has not been a problem, I am going to close this
i believe this bug was already fixed in Juno, but the bug was filed when a juno package that did not have hte fix wa used
we have been running juno for a while without seeing this
yamamoto 7:31 AM it it from a tempest run?
ryu 7:32 AM yes, it failed and then a fix was made
then some time later this test failed in a reported environment
but not since, and i believe that environment did not contain the aforementoined patch
well that is only my guess
@tomoe: do you know if we have ran juno tempest tests? (edited)
or plan to soon?
yamamoto 7:34 AM i think i've seen the error ('None' is not in ['IPv4', 'IPv6']) with non-midonet environment.  i thought it was normal.
ryu 7:35 AM oh as in this is an error from the negative test
ok good point, i will verify it
there was an issue with incompatible ethertype submitted (numerical vs string) before
which I was assuming was the cause but reading more carefully, i think you're right that it's a different issue (or non-issue)
https://bugs.launchpad.net/networking-midonet/+bug/1482080
In devstack settings file for stable/kilo, the midonet branch should be pointing to 'staging/v2015.06' instead of master for tempest tests since the master midonet code will soon become incompatible.
this can be included in part of the devstack clean-up
yamamoto 7:39 AM is it about v1 removal?
https://review.openstack.org/#/c/220887/
ryu 7:40 AM @yamamoto: it was meant to include that and also pinning the plugin to the released midonet.  Thanks for that patch.  Let's use the patch for this ticket
yamamoto 7:41 AM is staging is better than stable?
ryu 7:42 AM good question, it's hard to say.  Staging gets bug fix backports, and stable gets these only if new midonet is released (if at all)
stable is created from staging
i think stable is fine
let's keep it that way
it's what users use
https://bugs.launchpad.net/networking-midonet/+bug/1475861  I'm going to change this to a blueprint.  Keystone v3 support is a new feature not a bug.
Error seen in the Red Hat dashboard after enabling keystone v3 in horizon: it appears that Horizon is making a call: get_version_from_service(service) and it's trying to parse the endpoints of the service, and at least for the midonet service the array of endpoints is empty and that throws an error: IndexError: list index out of range Extract from the request: ```Environment: Request Method: GET Request URL: http://1.2.3.4/dashboard/admin/info/ Django Version: 1.6.5 Python Version: 2.7.5...
https://bugs.launchpad.net/networking-midonet/+bug/1475862
This is not a blocker, but we should definitely look at it. The test setUpClass (tempest.api.network.admin.test_lbaas_agent_scheduler LBaaSAgentSchedulerTestJSON) FAIL fails because our plugin reports the following supported extensions: root@jenkins-centos7-kilo-controller ~(keystone_admin)$ neutron ext-list +-----------------------+---------------------------------+ | alias | name | +----------------------...
i have not had chance to verify this, but will do so soon
but I believe this is already fixed as noted in the comment
we should already be skipping this test as tempest tests are passing
https://bugs.launchpad.net/networking-midonet/+bug/1477377 this is alos fixed, but I will update with more detailed description and close it
for the latest version of devmido, neutron importer is turned off by default.
https://bugs.launchpad.net/networking-midonet/+bug/1490852
this bug tracks the status of decomposition phase2 for midonet plugin
i'm going to set this to 'high' priority
thanks @yamamoto for the patch and looks like it's close to getting merged
yamamoto 7:54 AM i tend to think it low-priority
ryu 7:54 AM for networking-midonet?
yamamoto 7:55 AM real bugs are more important
ryu 7:56 AM ok
one question, after the neutron patch is merged
is that going to break networking-midonet at all?
well maybe this should have been a blueprint instead
as it's not technically a bug
yamamoto 7:58 AM i think Q_PLUGIN_CLASS need to be updated for v1
ryu 7:58 AM will set it to low for now
we can revisit in the next meeting how it looks by then, whether we need to give urgent attention
yamamoto 7:59 AM decomposition status for each vendors are usually tracked by bug
ryu 7:59 AM i see, and they are typically set to 'low' priority?
i don't quite understand why this is considered a bug but if that's how it is in neutron, so be it
yamamoto 7:59 AM no idea about priority
ryu 8:00 AM low is 'fix when convenient' so my assumption here is that it doesn't really need to be fixed for liberty
for it to keep working
yamamoto 8:01 AM my understanding is hard deadline is M
ryu 8:01 AM ok we'll keep them as is then
https://bugs.launchpad.net/networking-midonet/+bug/1490921
Neutron change Ia4cad678e6c722ca05821dbdbf05d61523246a86 broke the tests.
https://review.openstack.org/#/c/219216/  looks like we have several test failures
any idea on the cause?
yamamoto 8:03 AM i put a gerrit link on the bug
https://review.openstack.org/#/c/219216/
ryu 8:04 AM ah this one:  https://bugs.launchpad.net/neutron/+bug/1490917
change I5a78d7f32e8ca912016978105221d5f34618af19 broke plugins which calls create_router with a surrounding transaction. eg. networking-midonet.
yamamoto 8:04 AM neutron introduced a new way to manage providers recently
ryu 8:05 AM ok thanks for fixing these
yamamoto 8:05 AM isn't the commit message of the proposed fix clear enough?
if so please vote -1
i'm not sure how 1490917 should be fixed yet
i'll ping armax later
ryu 8:06 AM i was referring to the 1490917 bug not the lbaas test failures
then i found that you added a link in one of the review comments
the lbaas provider issue was never unclear
so it all makes sense now, thanks
ok we should end the meeting as we are over the time limit as usual.  Thanks for your participations! 
```