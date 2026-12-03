# Logging

```
project: openshift-logging
```

## Bastion Host Private IP

Check the RHEL bastion host's private IPv4 address in the AWS EC2 console.

**AWS Console > EC2 > Instances > bastion > Details > Private IPv4 addresses**

- `192.168.x.x` → RHEL bastion host (Private IP)
- Example: `192.168.0.117`

Use this private IP address as the external Syslog server destination.