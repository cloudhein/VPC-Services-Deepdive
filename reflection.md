## Best Practices in production usecases

1. In Task 2.1 you opened SSH from 0.0.0.0/0. In a real company, what would you restrict it to instead, and how?
```bash
In a real company, we would restrict SSH access to specific IP addresses or ranges that are known and trusted by the company(like VPN IP address range).
```

2. You copied a private key onto the bastion in Task 3.2. Name two reasons this is a bad practice and one alternative.
```bash
1. It can lead to security risks if the private key is compromised on the bastion host.
2. Key pairs are long-lived credentials which has security risk compared to role based access.

Alternative: Instead of copying the private key to the bastion host, we can use AWS Systems Manager Session Manager to securely connect to the instances without needing to manage SSH keys. This allows for secure and auditable access to instances without exposing SSH ports or managing key pairs.
```

3. When would you choose a Gateway Endpoint vs an Interface Endpoint vs just using the NAT Gateway?
```bash
Gateway Endpoint: If you want to access supported AWS services like S3 and DynamoDB securely and cost-effectively without traversing the public internet, a Gateway Endpoint is the best choice.
Interface Endpoint: If you need to access AWS services that are not supported by Gateway Endpoints and if you still require private access(via private link-AWS backbone network) & low latency despite the cost, an Interface Endpoint is the best choice.
NAT Gateway: If you want to allow instances in a private subnet to access the internet for updates or external services, a NAT Gateway is the best choice.
```

4. VPC Peering vs Transit Gateway — when does Transit Gateway start to make sense?
```bash
VPC Peering is suitable for simple, low-scale scenarios where you need to connect a few VPCs. However, as the number of VPCs increases, managing peering connections can become complex and difficult to scale.
Transit Gateway starts to make sense when you have multiple VPCs and need a more scalable and manageable solution for interconnecting them. It provides a central hub for routing traffic between VPCs, simplifies network architecture, and allows for easier management of connectivity as the number of VPCs grows.
``` 