Midonet is working on integration with [Docker](https://docker.com). This will allow Docker networks to span effortlessly across multiple nodes and leverage midonet [[features|Home#feature-list]].

# Openstack
Integration with [[OpenStack]] works by means of the [nova-docker](https://github.com/stackforge/nova-docker) plugin Nova. The addition of support for the 'MIDONET' port type makes it so that on the compute hosts, for each container that is spawned, the networking is bound to the midonet virtual network just like it does in a common Nova + KVM deployment.

## Trying it out

The integration can be tested with Vagrant.

```bash
git clone https://github.com/celebdor/nova_docker_midonet.git
vagrant up
```

After the long provisioning that uses packstack, horizon will be reachable at the IPs configured in the Vagrantfile and you can log in to it using the following credentials:
* username: admin
* password: (you can obtain it executing the following code snippet)

```bash
vagrant ssh -c "cat ~/keystonerc_admin" 2> /dev/null | grep OS_PASSWORD | cut -d'=' -f2
```
