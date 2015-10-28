This web page is a guide through the mysteries of deploy Devstack with MidoNet.

## What's Devstack?

If you really need to read this section, please go to [devstack project page](http://docs.openstack.org/developer/devstack/) to enlighten yourself and discover cheerfully in what sort of madness you are attempting to get involved.

## Motivation

Historically, the way to install MidoNet from sources was [Midostack](https://github.com/midonet/midostack). Midostack is as flaky as Devstack is, but there is a lot of code that we have had to maintain without having enough people to be constantly looking at what's going on. We have made an effort to deprecate it and integrate it more with the [devstack](https://github.com/openstack-dev/devstack) project, now that it has a [plugin system](http://lists.openstack.org/pipermail/openstack-dev/2015-February/056257.html)

## Devstack is not for everybody

Devstack is a **development** tool to provide an integrated environment for all the OpenStack services based on sources. Since OpenStack does not provide nightly build packages, it is the best tool for a Continuous Integration framework for **developers** who need to stay synchronized with OpenStack upstream development. Let me highlight again: it is a **development** tool. The lack of current package-based integration deployment tools for MidoNet, it has forced us to use it as the only integration tool for CI jobs. But this is not its main purpose. We are trying to fill this gap with current  [arrakis](https://github.com/midonet/arrakis) project and even with the [midonet dockerfile](https://github.com/midonet/midonet-dockerfile) project. They both are not ready yet.

## Clone Devstack

To build MidoNet from sources using Devstack, first clone it:

```bash
 $ git clone https://github.com/openstack-dev/devstack
 $ cd devstack
```

## Configure and Run Devstack
Create a file named `local.conf` in the `devstack` directory with the following text:

```bash
  #!/usr/bin/env bash

  [[localrc|local]]

  # Specify Neutron plugin to use
  Q_PLUGIN=midonet

  # Load the devstack plugin for midonet
  enable_plugin networking-midonet https://github.com/openstack/networking-midonet.git

  # Load the LBaaS driver for midonet
  enable_plugin neutron-lbaas https://git.openstack.org/openstack/neutron-lbaas
  NEUTRON_LBAAS_SERVICE_PROVIDERV1="LOADBALANCER:Midonet:midonet.neutron.services.loadbalancer.driver.MidonetLoadbalancerDriver:default"

```

For your convenience, if you want to run a lightweight version of `devstack`, you can copy the sample `local.conf.sample` file over to the `devstack` directory:

```bash
 $ cp $MIDONET_PLUGIN_DIR/devstack/local.conf.sample ./local.conf
```

Where `$MIDONET_PLUGIN_DIR` is the directory where
[MidoNet Neutron plugin](https://github.com/openstack/networking-midonet/) was cloned to.  With this configuration file, only Keystone, Nova, Glance and Neutron services are started.  If you want to enable horizon, add the following in `local.conf`:

```bash
enable_service horizon
```

That should be enough to build MidoNet from sources and run it with OpenStack. Now run Devstack:

```bash
 $ ./stack.sh
```

Default password for everything will be 'midonet'

## Configuration Options

Besides your common options in the devstack's _local.conf_ file, you may want to override the configuration options that MidoNet plugin adds to Devstack. These are documented in [README](https://github.com/openstack/networking-midonet/blob/master/devstack/README.rst)

## Limitations

* Only master branch works right now. Don't switch Devstack branch to any stable/*
* `rejoin_stack.sh` has not been tested yet

## Troubleshooting

As Devstack does, midonet plugin spawns the services in a screen session called **mido**. If there has been an error deploying devstack and you want to find the reason, attach your console to the screen session via

```bash

  screen -r mido

```

and walk through the services running (or not).

Another recommendation is to set the **SCREEN_LOGDIR** environment value to an easy-to-remember directory, such as **SCREEN_LOGDIR=/tmp** in _local.conf_. Dive into the service logs using the -R _less_ option:

```bash

  less -R /tmp/screen-q-svc.log

```
