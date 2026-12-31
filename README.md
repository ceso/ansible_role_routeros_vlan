<!-- roles/ansible_role_routeros_vlan/README.md -->

# ansible_role_routeros_vlan

[![Molecule](https://github.com/ceso/ansible_role_routeros_vlan/actions/workflows/molecule.yml/badge.svg)](https://github.com/ceso/ansible_role_routeros_vlan/actions/workflows/molecule.yml)

Configures the VLANs of a MikroTik RouterOS router or switch: the bridge `BR_VLAN`, its ports and VLAN table, and on a router the VLAN interfaces with their addresses and interface lists.

# Requirements

- RouterOS 7.24 or later
- The collections in `requirements.yml` and the Python packages in `requirements.txt`

# Role variables

The lists take RouterOS entries, with the option names of RouterOS.

## Switches

| Name | Description | Default |
|------|-------------|---------|
| `routeros_vlan_configure_dhcp_snooping` | Accept DHCP servers only on ports with `trusted: true` | `true` |

## Bridge

| Name | Description | Default |
|------|-------------|---------|
| `routeros_vlan_management_ports` | Ports the role must leave alone, required | `[]` |
| `routeros_vlan_wan_port` | Port of the internet connection, refused in the bridge | `""` |
| `routeros_vlan_trunk_ports` | `/interface bridge port` of the ports that carry tagged VLANs; the role sets `frame-types`, `hw`, `ingress-filtering` and `pvid` | `[]` |
| `routeros_vlan_access_ports` | `/interface bridge port` of the ports of one VLAN, its `pvid`; the role sets `frame-types`, `hw` and `ingress-filtering` | `[]` |
| `routeros_vlan_bridge_vlans` | `/interface bridge vlan`, one entry per VLAN | `[]` |

## Routing

| Name | Description | Default |
|------|-------------|---------|
| `routeros_vlan_interfaces` | `/interface vlan`, named `VLAN<ID>_<NAME>` | `[]` |
| `routeros_vlan_interface_list_members` | `/interface list member`, for the lists `VLAN`, `IFL_T_LAN_INTERNET_ACCESS` and `IFL_T_LAN_DHCP_CLIENTS` | `[]` |
| `routeros_vlan_addresses` | `/ip address`, with the prefix length | `[]` |

# Dependencies

None.

# Example Playbook

A switch with a trunk to the router on `ether1` and VLAN 310 on `ether2`. The role sets `pvid` 666, an unused VLAN, on trunk ports and on the bridge itself.

```yaml
- name: Configure RouterOS VLANs
  hosts: switches
  connection: local
  gather_facts: false
  module_defaults:
    group/community.routeros.api:
      hostname: "{{ ansible_host }}"
      username: "{{ api_username }}"
      password: "{{ api_password }}"
      tls: true
  roles:
    - role: ansible_role_routeros_vlan
      routeros_vlan_management_ports: ["ether7", "ether8"]
      routeros_vlan_trunk_ports:
        - interface: "ether1"
          bridge: "BR_VLAN"
          trusted: true
      routeros_vlan_access_ports:
        - interface: "ether2"
          bridge: "BR_VLAN"
          pvid: 310
      routeros_vlan_bridge_vlans:
        - bridge: "BR_VLAN"
          vlan-ids: 310
          tagged: "ether1"
          untagged: "ether2"
```

# Tags

`vlan`, `bridge`, `vlan_interface`, `address`.

# License

MIT

<!-- eof -->
