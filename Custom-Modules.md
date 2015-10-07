# Custom Ansible Modules used by Slimer

Slimer uses a couple of custom ansible modules that are found in `library/`

```
module: iptables
short_description: appends iptables rules to a run time configuration and saves the resulting iptables rule chain to disk
options:
    protocol:
        required: true
        choices: ['tcp', 'udp']
    port:
        required: true
        description: a comma seperated list of ports to use
    source:
        required: false
        description: the IP address to filter for source of packets in form of CIDR notation XX.XX.XX.XX/YY
    dest:
        required: false
        description: the IP address to filter for destination of packets in form of CIDR notation XX.XX.XX.XX/YY
    comment:
        required: false
        description: a string containing a descriptive comment about the rule.
    chain:
        required: false
        default: 'INPUT'
```