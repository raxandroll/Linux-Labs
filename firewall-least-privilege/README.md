# Firewalld Zones and Least-Privilege Access
## 1. Objective

The goal of this lab is to configure firewalld on server1 so that only one approved client can access a demo application running on TCP port 8080.

A second server on the same network must be denied access.

## 2. Environment and Requirements
Component	Details
- **Application:**	qlabs-demo
- **Host:**	server1
- **Protocol:**	TCP
- **Port:**	8080
- **Approved client:**	10.77.0.11
- **Unauthorized server	server2:** (10.77.0.12)
- **Application server IP:**	10.77.0.21
- **Firewall zone:**	public

Expected result:

The approved client can access the application.
server2 cannot access the application.
The firewall rule remains active after a reboot.
## 3. Inspecting the Existing Firewall Configuration

Before making any changes, I inspected the active firewalld zones and existing rules on server1.

### 3.1 Identify the active zone
```bash
ssh -n server1 firewall-cmd --get-active-zones
```

Output:

```text
public (default)
  interfaces: eth0
```

The active zone is public, and the network interface eth0 is assigned to it.

### 3.2 Inspect the runtime configuration
```bash
ssh -n server1 firewall-cmd --list-all
```

Output:

```text
public (default, active)
  target: default
  ingress-priority: 0
  egress-priority: 0
  icmp-block-inversion: no
  interfaces: eth0
  sources:
  services: cockpit dhcpv6-client ssh
  ports:
  protocols:
  forward: yes
  masquerade: no
  forward-ports:
  source-ports:
  icmp-blocks:
  rich rules:
```

The runtime configuration shows that:

The public zone is active.
The eth0 interface belongs to this zone.
SSH, Cockpit, and DHCPv6 client services are allowed.
No additional ports or rich rules are configured.
### 3.3 Inspect the permanent configuration
```bash
ssh -n server1 firewall-cmd --permanent --list-all
```

The permanent configuration contains the existing allowed services but does not have the eth0 interface assigned.

This highlights the difference between runtime and permanent firewall configurations.

### 3.4 Verify that the application is listening
```bash
ssh -n server1 'ss -lntp | grep 8080'
```

Output:

```text
LISTEN 0 5 0.0.0.0:8080 0.0.0.0:* users:(("qlabs-demo",pid=1344,fd=3))
```

The application is listening on TCP port 8080 on all IPv4 interfaces.

### 3.5 Test the initial connectivity

From the approved client:

```bash
curl -s --max-time 4 http://server1:8080/ || echo 'client: blocked'
```

Output:

```text
client: blocked
```

The initial connection fails, so the firewall needs to be configured to allow the approved client.

## 4. Configuring Least-Privilege Access

Instead of opening TCP port 8080 to the entire network, I used a firewalld rich rule to allow traffic only from the approved client's IP address.

This follows the principle of least privilege: only the required source is granted access to the required service.

### 4.1 Define the rich rule
```bash
rule="rule family=ipv4 source address=10.77.0.11 port port=8080 protocol=tcp accept"
```

The rule specifies:

family=ipv4: Applies to IPv4 traffic.
source address=10.77.0.11: Only allows the approved client's IP address.
port port=8080: Targets TCP port 8080.
protocol=tcp: Applies to TCP traffic.
accept: Allows matching traffic.
### 4.2 Apply the runtime rule
```bash
firewall-cmd --add-rich-rule="$rule"
```

This applies the rule immediately but does not guarantee that it will survive a reboot.

### 4.3 Make the rule permanent
```bash
firewall-cmd --permanent --add-rich-rule="$rule"
```

This saves the rule in the permanent firewalld configuration.

### 4.4 Verify both configurations

Runtime:

```bash
firewall-cmd --list-rich-rules
```

Permanent:

```bash
firewall-cmd --permanent --list-rich-rules
```

Both configurations should contain the new rich rule.

## 5. Verifying Access

After configuring the firewall, I tested connectivity from both the approved and unauthorized systems.

### 5.1 Test from the approved client

Test using the server hostname:

```bash
curl -s --max-time 5 http://server1:8080/
```

Test using the server IP address:

```bash
curl -s --max-time 5 http://10.77.0.21:8080/
```

Expected result: Both requests should successfully reach the application.

### 5.2 Test from the unauthorized server

From server2, run:

```bash
ssh -n server2 'curl -s --max-time 5 http://server1:8080/ || echo "server2: blocked"'
```

Expected result:

```text
server2: blocked
```

The unauthorized server cannot access the application because its source IP address does not match the rich rule.

## 6. Conclusion

In this lab, I configured firewalld to restrict access to a demo application using a source-specific rich rule.

Only the approved client (10.77.0.11) can access TCP port 8080 on server1. The second server (10.77.0.12) is denied access.

The rule was added to both runtime and permanent configurations.

This lab demonstrates how firewalld zones and rich rules can be used to enforce network access restrictions while following the principle of least privilege.

Key takeaway: Instead of opening a port to an entire network, restrict access to only the specific systems that need it.
