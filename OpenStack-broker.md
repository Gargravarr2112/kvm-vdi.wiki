# OpenStack broker  
## Description

Currently OpenStack provides HTML5 console connections only. This limits VDI functionality alot.
(no sound nor USB device redirection). This service is designed to route raw SPICE channels from
isolated OpenStack network to public network. It also performs ephemeral VM maintenance.

## ConsoleProxy module

**Explanation**  

This module performs redirection of SPICE channels.  

**Syntax**

Communication with broker is done by sending json-formatted commands via UNIX socket:

`/usr/local/kvm-vdi/kvm-vdi-broker.sock`

`{"command":"make-spice-channel","hypervisor_ip":"IP_OF_COMPUTE_NODE","spice_password":"SPICE_CHANNEL_PASSWORD","spice_port":"SPICE_CHANNEL_PORT","vm_id":"OPENSTACK_VM_ID"}`

Broker should create a TCP socket in public network, and listen on it for 5 seconds
it also sends reply to UNIX socket with json-formatted message of port number SPICE client should connect to:

`{"spice_port":13000}`

Port range, which broker will use for opening public connections is configured in `/etc/kvm-vdi/kvm-vdi.cfg`:

    [broker]
    port_range=13000:13020


## VMBuild module

This module performs ephemeral VM maintenance

**Explanation**

After client disconnects from VDI VM, it has to be cleared of any information left.  
If VDI VM is not accessed for a time, defined in config.php `$return_to_pool_after` parameter, system assumes, that machine should be recreated.  
Broker deletes VM and its image, creates new image by snapshotting its parent VM and spawns new VDI machine.  
If no error occurs, VDI VM is marked as available in VDI pool.