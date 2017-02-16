## Dependencies

LabProject uses [Open vSwitch](http://openvswitch.org/) (or OVS) for creating virtual switches. This will need to be installed on the system.

## Permissions

To use Open vSwitches, LabProject needs to have access to run the `ovs-vsctl` command as the user that the VM server will be runnning as. This is best done through sudo.

To use sudo, add a line to the sudoers file similar to the following:

```
<USER> ALL=(ALL) NOPASSWD: /usr/bin/ovs-vsctl
```

LabProject also needs access to the `ip` command to create and manage tap interfaces and other network ports. This can also be set in sudoers file similar to the following:

```
<USER> ALL=(ALL) NOPASSWD: /sbin/ip
```

## Configuration

The VM server requires a particular networking setup. 

* There must be a virtual switch named `external`
* The external interface of the VM server must be assigned to this switch (The IP will need to be assigned to `external`'s interface)
* LabProject assumes that the internet will be accessible via this switch setup. Labs will be given ports on the `external` to get access to the internet and external network.

A network for VM maintenance will be created and managed by the front-server.