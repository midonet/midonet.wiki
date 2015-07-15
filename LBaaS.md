MidoNet supports Neutron's standard LBaaS (Load Balancer as a Service) API, but there are key differences between the users must be aware of. 

MidoNet load balancer is an L4 load balancer.  One of the key design goals of the MidoNet L4LB is that it supports two-arm mode setup for the following reasons:

* To support the common use case of using an external IP for the VIP and private IPs for the backends.  This means that NAT must happen in the load balancer.  Also, to avoid needing to change the default gateway of the backends, the load balancer must act as their default gateway.  To achieve this, MidoNet L4LB must always be attached to a virtual router.
* To support source IP transparency.  In a one-arm mode, since the load balancer must act as a full proxy, SNAT must be applied on the load balanced traffic.  But because MidoNet load balancer is a L4 load balancer, it does not have a way to store the original source IP in the HTTP header (such as X-Forwarded-For), losing source IP transparency.

A few limitations exist in our current implementation of L4 Load Balancing with Neutron.

First, whereas one standard work flow for deploying an LBaaS topology in Neutron involves assigning a private IP to a VIP, then associating a Floating IP to the VIPs port, Midonet's Neutron integration does not support associating floating IPs to VIP ports. The reason for this is that Midonet will first Load Balance traffic, then NAT the floating IP address to the private IP address. However, we can still use external IPs with the VIP: Simply assign an IP to the VIP from a public Subnet.

Second, although using a router is required as a part of an LBaaS topology where the VIP can be reached from outside the outside world, it is not generally required in Neutron. It is, however, required as a part of all Midonet Neutron LBaaS deployments. In Midonet's topology, all load balancing happens at a router, and therefore we require that a router be associated with a Pool. Do do this, all that is required is that the subnet associated with a pool object must have a router with an interface in that subnet.

Third, the client that is sending traffic to the load balancer must not be in the same subnet as the VIP because the traffic must reach the router before load balancing takes effect.

Finally, any API related to 'stats' are not supported by MidoNet's LBaaS.
