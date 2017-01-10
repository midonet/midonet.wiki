# Load Balancing in MidoNet

MidoNet's load balancer is an L4 load balancer (L4LB). One of the key design goals of the MidoNet L4LB is that it supports two-arm mode setup for the following reasons:

* To support the common use case of using an external IP for the VIP and private IPs for the backends.

    This means that NAT must happen in the load balancer. Also, to avoid the need to change the default gateway of the backends, the load balancer must act as their default gateway. To achieve this, MidoNet L4LB must always be attached to a virtual router.

* To support source IP transparency.

    In a one-arm mode, since the load balancer must act as a full proxy, SNAT must be applied on the load balanced traffic. But because MidoNet's load balancer is an L4 load balancer, it does not have a way to store the original source IP in the HTTP header (such as X-Forwarded-For), losing source IP transparency.

## Neutron Load Balancing

MidoNet supports Neutron's standard Load Balancer as a Service (LBaaS) API for both version 1 and version 2, but there are key differences that the users must be aware of for each. 

### Neutron LBaaS V1

* Whereas one standard work flow for deploying an LBaaS topology in Neutron involves assigning a private IP to a VIP, then associating a floating IP to the VIP's port, MidoNet's Neutron integration does not support associating floating IPs to VIP ports. The reason for this is that MidoNet will first load balance traffic, then NAT the floating IP address to the private IP address. However, we can still use external IPs with the VIP: Simply assign an IP from a public subnet to the VIP.
* Although using a router is required as a part of an LBaaS topology where the VIP can be reached from the outside world, it is not generally required in Neutron. It is, however, required as a part of all MidoNet Neutron LBaaS deployments. In MidoNet's topology, all load balancing happens at a router, and therefore we require that a router is being associated with a pool. To do this, the only requirement is that the subnet associated with a pool object must have a router with an interface in that subnet.
* The client that is sending traffic to the load balancer must not be in the same subnet as the VIP, because the traffic must reach the router before load balancing takes effect.
* Any APIs related to 'stats' are not supported by MidoNet's LBaaS.
* Only the TCP protocol is supported for pools, listeners, and health monitors.
* Only "SOURCE_IP" session persistence is supported for pools.
* Only the "ROUND_ROBIN" load balancing algorithm is supported for pools.
* Neutron providers are not supported.

### Neutron LBaaS V2

Neutron altered the structure of the load balancing topology for V2, thus enabling some layouts that were previously difficult or under-performing.  When a load balancer object is created in neutron, a new MidoNet router will now be created.  This is different from V1 behavior, and changes some of the caveats when using Neutron LBaaS V2 with MidoNet:

* A separate VIP port is now created.  This is a standard port and can be treated as such.  This port is also visible in Neutron.  This means this port can now be assigned a FIP, meaning the use case of creating an internal VIP on a tenant network and then allowing it to have external access via a FIP is now possible with MidoNet.
* The client which is sending traffic to the VIP can now exist on any network.  As the VIP port is now a physical, visible port which is connected to MidoNet-specific router, the traffic will be appropriately routed, load balanced, and re-routed accordingly, no matter where the originating sender or destination pool member is located.
    * The only caveat here is that all pool members must be route-able from the VIP port and the network the VIP port is attached to.  If a pool member is on a different tenant network from the load balancer, routes must be put into place to allow traffic from the load balancer to reach those members.
* A Neutron user no longer has to worry about the hidden router attached to the load balancer.  This is now taken care of internally.  All a Neutron user must do is use the Neutron API to create the load balancer with a VIP address, and the creation of the internal MidoNet objects will happen automatically.
* Several new features were added to the Neutron API to support Layer 7 load balancing.  These are not used for the MidoNet Layer 4 load balancer and will be ignored upon load balancer and pool creation.
* As with Neutron V1, 
    * Only the TCP protocol is supported for pools, listeners, and health monitors.
    * Only "SOURCE_IP" session persistence is supported for pools.
    * Only the "ROUND_ROBIN" load balancing algorithm is supported for pools.
    * Neutron providers are not supported.