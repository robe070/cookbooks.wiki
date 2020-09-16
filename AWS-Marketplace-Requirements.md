# Preparing your AWS CloudFormation template
To build your AWS CloudFormation templates, you must meet the template prerequisites and provide the required input and security parameters. When submitting your AWS CloudFormation template, use the guidelines in the following sections.
## Template prerequisites
* Verify that the template is launched successfully through the AWS CloudFormation console in all Regions enabled for your product. You can use this tool to test your templates: https://github.com/aws-quickstart/taskcat.
* If you are creating a single-AMI product, the template must contain only one AMI.
* AMIs must be in a mapping table for each region. The AWS Marketplace team updates the AMI IDs after they're cloned.
* Build templates so that they do not depend on the use in a particular availability zone (AZ). Not all customers have access to all AZs, and AZs are mapped differently for different accounts.
* You can include dependencies such as Lambda functions, config files, and scripts with your AMI. For more information, see Create a serverless application (p. 74).
* If you're building a clustered solution using an Auto Scaling group, we recommend that you account for a scaling event. The new node should join the running cluster automatically.
* Even for single-node products, we recommend using an Auto Scaling group.
* If your solution involves a cluster of multiple instances, consider using placement groups if you want low network latency, high network throughput, or both among the instances.
* If your solution involves Docker containers, you must incorporate the Docker images into the AMI.
* For ease of review by the AWS Marketplace team and transparency to the customer, we recommend that you add comments in your UserData section.
## Template input parameters
* Input parameters to the template must not include the AWS Marketplace customer's AWS credentials(such as passwords, public keys, private keys, or certificates) or personal information such as email address.
* Do not set defaults for parameters such as remote access, CIDR/IP, or passwords for databases. The customer must provide these as input parameters.
* For sensitive inputs such as passwords, choose the No Echo property and enable stronger regular expression. For other inputs, set the most common inputs along with appropriate helper text.
* Use AWS CloudFormation parameter types for inputs where available.• Use AWS::CloudFormation::Interface to group and sort input parameters.
## Network and security parameters
* Ensure that the default SSH port (22) or RDP port (3389) isn't open to 0.0.0.0.
* Instead of using the default virtual private cloud (VPC), we recommend that you build a VPC with appropriate access control lists (ACLs) and security groups. Only AWS accounts created before December 4, 2013, support EC2-Classic.
* Access to the customer's AWS environment should be enabled using an IAM role to call AssumeRole from the AWS Security Token Service.
* Set IAM roles and policies to grant the least privilege and enable write access only when absolutely necessary. For example, if your application needs only S3:GET, PUT, and DELETE operations, specifythose actions only. We don't recommend the use of S3:* in this case.