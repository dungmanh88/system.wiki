## Server Instance
```
openstack server list
nova list
nova delete <instance-name>
```

## Service
```
openstack service list
openstack service show <service-name>
```

## Identity
```
openstack user list
openstack role list
openstack project list
```

## Image
```
openstack image list
```

## Security group
```
openstack security group list
```

## Key pair
```
openstack keypair list
```

## Flavor
```
openstack flavor list
```

## Network
### Network list
```
openstack network list
neutron net-list
neutron net-delete <net id>
neutron net-show <net id>
```

### Agent list of neutron component
`neutron agent-list`

### Subnet list
```
neutron subnet-list
neutron subnet-show <subnet-id>
neutron subnet-delete <subnet-id>
```

### Router list
```
neutron router-list
neutron router-show <router name | router id>
neutron router-interface-delete <subnet-id>
neutron router-gateway-clear <router name>
neutron router-delete <router name>
```

### View internal interface of router
`neutron router-port-list <router name | router id>`

### View floating ip list
```
neutron floatingip-list
neutron floatingip-delete <floating-ip>
```

### View bridge
`brctl show`

### Network namespace list
`ip netns list`

### Run ip addr list in a specific namespace
`ip netns exec <netns> ip addr list`

### View all ports in neutron
```
neutron port-list
neutron port-delete <port id>
```

### View port status
`neutron port-show <port-id>`

## VM Management
`openstack console url show <instance-name>`