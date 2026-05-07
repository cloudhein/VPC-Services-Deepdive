## Concept Questions & Solutions

1. What is the relationship cardinality between an IGW and a VPC? Why?
```bash
If we want to give Internet Access to the VPC, Internet Gateway(IGW) must be created first and attached to your VPC.
```

2. The route table already had one route before you added 0.0.0.0/0. What was it, what was its target, and why does it exist by default?
```bash
When we create VPC, the default route table is created automatically. If we don't explicitly associated the subnets with route tables, the default route table is automatically attached to all subnets inside your VPC. 
The default route table has only one route, which is the local route for communication within the VPC. The target for this route is "local", and it allows instances within the VPC to communicate with each other without needing to go through an Internet Gateway or any other routing device. This route exists by default to ensure that instances within the VPC can communicate with each other seamlessly.
```

3. Open the role and look at the Trust relationships tab. What does the JSON say? Explain in your own words what "trust policy" means and how it differs from "permissions policy."
```bash
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "ec2.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}

The above JSON file is the trust policy.
Trust policy defines which services(identities) is allowed to use(assume) the role.
Permission Policy defines the authorization for that services(identities) so that it will have specific iam permission to communicate to other aws services.
```

4. What is the difference between an AWS managed policy, a customer managed policy, and an inline policy? When would you use each?
```bash
AWS Managed Policy: These are pre-defined policies created and maintained by AWS. 
Customer Managed Policy: These are policies that you create and manage yourself. They allow you to define specific permissions tailored to your needs.
Inline Policy: These are policies that are directly embedded within a role.
```

5. What's the difference between a Gateway Endpoint and an Interface Endpoint? Which AWS services support Gateway Endpoints? Why might you still pay for an Interface Endpoint despite the cost?
```bash
Gateway Endpoint: A gateway endpoint is a gateway that you specify as a target for a route in your route table for traffic destined to a supported AWS service.
1. It currently support only 2 AWS Services like S3 and DynamoDB
2. It is no cost to use 
3. It use AWS backbone network(without traversing the public internet), so it more secure and low latency.

Interface Endpoint: 
1. It create ENIs in your subnet within VPC to communicate to a supported AWS services via private link(without traversing the public internet)
2. It has hourly cost and data processing cost for it use dedicated Elastic Network Interfaces (ENIs).
```

