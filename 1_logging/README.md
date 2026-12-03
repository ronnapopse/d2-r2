# Logging

```yaml
project: openshift-logging
```

## 1. Install tcpdump on the Bastion Host

Download and install the required RPM packages without registering
the RHEL bastion host with Red Hat Subscription Management.

```bash
mkdir -p /tmp/tcpdump-rpms
cd /tmp/tcpdump-rpms

BASE_URL="https://download.rockylinux.org/vault/rocky/9.6"

curl -fLO "${BASE_URL}/AppStream/x86_64/os/Packages/t/tcpdump-4.99.0-9.el9.x86_64.rpm" && \
curl -fLO "${BASE_URL}/BaseOS/x86_64/os/Packages/l/libpcap-1.10.0-4.el9.x86_64.rpm" && \
curl -fLO "${BASE_URL}/BaseOS/x86_64/os/Packages/l/libibverbs-54.0-2.el9_6.x86_64.rpm" && \
sudo dnf install -y \
  --disableplugin=subscription-manager \
  --disablerepo='*' \
  ./*.rpm
```

Verify the installation:

```bash
rpm -q tcpdump libpcap libibverbs
tcpdump --version
```

> **Note:** These Rocky Linux 9.6 RPM packages are intended
> for temporary lab purposes only and are not supported RHEL packages.

## 2. Identify the Bastion Host IP Addresses

Check the RHEL bastion host's public and private IPv4 addresses
in the AWS EC2 console.

**AWS Console > EC2 > Instances > bastion > Details**

- **Public IPv4 address:** Used temporarily for external Syslog validation.
- **Private IPv4 address:** `192.168.x.x` (e.g., `192.168.0.117`).

Since the OpenShift cluster and bastion host are located in separate
VPCs without confirmed private network connectivity, use the public
IPv4 address as the external Syslog destination for this lab.

## 3. Configure the Bastion Security Group

Allow inbound TCP traffic on port 514.

**AWS Console > EC2 > Instances > bastion > Security > Security Groups > Edit inbound rules**

| Parameter | Value |
|-----------|-------|
| Type | Custom TCP |
| Protocol | TCP |
| Port range | 514 |
| Source | Anywhere-IPv4 (0.0.0.0/0) |
| Description | OpenShift Syslog Forwarding |

> **Note:** This inbound rule is for temporary lab validation only.
> Remove the rule after completing the tcpdump validation.

## 4. Configure the External Syslog Destination

Update the ClusterLogForwarder configuration to use the bastion
host's public IPv4 address.

```yaml
  outputs:
  - name: rsyslog-ocp
    type: syslog
    syslog:
      rfc: RFC5424
      url: tcp://<BASTION_PUBLIC_IP>:514
```

Replace `<BASTION_PUBLIC_IP>` with the actual public IPv4 address
of the bastion host.

Apply the updated ClusterLogForwarder configuration.

## 5. Verify External Syslog Traffic

Run the following command on the bastion host to capture incoming
TCP traffic on port 514.

```bash
sudo tcpdump -nni any -l tcp port 514 -v
```

Verify that incoming TCP packets from the OpenShift cluster
reach the bastion host.

An active Syslog server is not required for this connectivity test.
Without a TCP listener, only TCP connection attempts can be observed,
not the actual Syslog messages.

| TCP Flag | Description |
|----------|-------------|
| SYN [S] | Incoming TCP connection attempt |
| RST [R.] | Connection rejected because no service is listening |

Receiving TCP SYN packets confirms that traffic from the
OpenShift cluster reaches the bastion host.

Press `Ctrl+C` to stop the packet capture.

## 6. Restore the Original Configuration

After completing the tcpdump validation, change the external
Syslog destination back to the bastion host's private IPv4 address.

```yaml
  outputs:
  - name: rsyslog-ocp
    type: syslog
    syslog:
      rfc: RFC5424
      url: tcp://<BASTION_PRIVATE_IP>:514
```

Replace `<BASTION_PRIVATE_IP>` with the actual private IPv4 address
of the bastion host (e.g., `192.168.0.117`).

Apply the updated ClusterLogForwarder configuration.

Remove the temporary inbound TCP 514 rule from the Bastion
Security Group.

**AWS Console > EC2 > Instances > bastion > Security > Security Groups > Edit inbound rules**

> **Important:**
> - Use the public IP address for temporary connectivity validation only.
> - Do not transmit sensitive logs over unencrypted public TCP connections.
> - Restore the private IP address immediately after validation.
> - Restoring the private IP stops forwarding to the public IP but may
>   cause connection retries if the private destination is unreachable.
> - To completely disable external Syslog forwarding, remove the
>   corresponding Syslog pipeline and output from the
>   ClusterLogForwarder configuration.