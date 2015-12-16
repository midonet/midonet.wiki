## 2015-08-11
```
@here: hi everyone.  Sorry I am so late to the integration meeting

ryu [4:28 PM]
i completely forgot but if anyone's around, let's do it now

yantarou [4:29 PM] 
everyone forgot :wink:

ryu [4:33 PM] 
ok then let me just provide some updates as we have some good progress on various projects

ryu [4:35 PM]
first, ML2 for Liberty is close to completion.  There is a patch https://review.openstack.org/#/c/208785/ that implements the ML2 drivers, and @joe is going to submit another patch after that which should be the last one

ryu [4:35 PM]
by completion, i mean unit tests passing, we still need to set up the gate and do more testing

ryu [4:35 PM]
but unit tests are passing

ryu [4:36 PM]
there is also a patch for 'extra routes' extension in review:  https://review.gerrithub.io/#/c/242691/  which is very close to getting merged

ryu [4:37 PM]
distributed metadata patch is also in review https://review.gerrithub.io/#/c/239606/ and it is also getting close to completion.  Great job @yamamoto !

ryu [4:38 PM]
i've also gotten started on FWaaS, both translation and neutron plugin:  https://review.gerrithub.io/#/c/242758/  https://review.openstack.org/#/c/210844/

ryu [4:38 PM]
they are still WIP

ryu [4:39 PM]
tap-as-a-service has been pushed to stackorge:  https://github.com/stackforge/tap-as-a-service  so we can leverage this API to implement port mirroring

GitHub
stackforge/tap-as-a-service
tap-as-a-service - Tap-as-a-Service is a project to introduce the functionality of port mirroring in OpenStack Neutron provisioned networks.

ryu [4:39 PM]
this work has started also

ryu [4:40 PM]
the agent side is still implementing port mirroring, and the neutron side has not started

yantarou [4:45 PM] 
thanks for the update @ryu
```