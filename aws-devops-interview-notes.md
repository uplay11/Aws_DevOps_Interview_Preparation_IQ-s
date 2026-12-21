# AWS & DevOps Interview Notes

Beginner-friendly AWS interview questions and answers, with simple
explanations and practical examples.

## Table of Contents

-   [AWS Fundamentals](#aws-fundamentals)
    -   [What is AWS?](#what-is-aws)
    -   [Types of Cloud Computing](#types-of-cloud-computing)
    -   [Region and Availability Zone](#region-and-availability-zone)
    -   [Scalability](#scalability)
    -   [High Availability](#high-availability)
-   [Amazon EC2](#amazon-ec2)
    -   [AMI](#amazon-machine-image-ami)
    -   [Instance Type](#instance-type)
    -   [Key Pair](#key-pair)
    -   [Security Group and NACL](#security-group)
    -   [EBS and Elastic IP](#ebs-elastic-block-store)
    -   [Auto Scaling Group](#auto-scaling-group-asg)
    -   [EC2 Purchasing Options](#ec2-purchasing-options)
-   [Amazon S3](#amazon-s3)
    -   [S3 Bucket](#s3-bucket)
    -   [Versioning](#versioning-in-s3)
    -   [Storage Classes](#s3-storage-classes)
    -   [S3 vs EBS](#difference-between-s3-and-ebs)
-   [AWS IAM](#aws-iam)
    -   [IAM User and Group](#iam-user)
    -   [IAM Role](#iam-role)
    -   [IAM Role vs IAM User](#iam-role-vs-iam-user)
    -   [AWS STS](#aws-sts)
-   [Amazon VPC](#amazon-vpc)
    -   [VPC Components](#vpc-components)
    -   [Public vs Private Subnet](#public-vs-private-subnet)
    -   [Internet Gateway and NAT Gateway](#internet-gateway-igw)
    -   [Route Table](#route-table)
    -   [CIDR](#cidr)
-   [AWS Lambda](#aws-lambda)

------------------------------------------------------------------------

# AWS Fundamentals

## What is AWS?

AWS (Amazon Web Services) is a cloud computing platform provided by
Amazon. It offers services such as computing, storage, networking,
databases, and security over the internet. It allows users to build,
deploy, and manage applications without maintaining physical servers.

**Examples:** - EC2 --- virtual servers - S3 --- object storage - RDS
--- managed databases

## Types of Cloud Computing

There are three main cloud deployment models:

1.  **Public Cloud:** Cloud services are provided over the internet and
    shared across multiple customers.\
    Examples: AWS, Microsoft Azure, and Google Cloud.
2.  **Private Cloud:** Cloud infrastructure is dedicated to a single
    organization.\
    Example: A company maintains its own private cloud infrastructure.
3.  **Hybrid Cloud:** A combination of public and private cloud
    environments.\
    Example: A company stores sensitive data in a private cloud and runs
    applications on AWS.

## Region and Availability Zone

### What is an AWS Region?

An AWS Region is a geographical location where AWS has multiple data
centers. Each Region operates independently and contains multiple
Availability Zones.

**Example:** Mumbai Region --- `ap-south-1`.

### What is an Availability Zone?

An Availability Zone (AZ) is one or more physically separate data
centers within an AWS Region. Each AZ has independent power, networking,
and cooling infrastructure to improve availability.

**Example:** `ap-south-1a` and `ap-south-1b` are Availability Zones in
the Mumbai Region.

### Difference Between Region and Availability Zone

  -----------------------------------------------------------------------
  Region                              Availability Zone
  ----------------------------------- -----------------------------------
  A geographical area where AWS       An isolated location within a
  provides cloud services.            Region.

  Contains multiple Availability      Contains one or more data centers.
  Zones.                              

  Example: Mumbai (`ap-south-1`).     Example: `ap-south-1a`.
  -----------------------------------------------------------------------

## Scalability

Scalability is the ability of a system to increase or decrease its
resources based on application workload or traffic requirements.

**Types of scaling:**

1.  **Vertical Scaling:** Increasing the capacity of an existing server,
    such as adding more RAM or CPU.
2.  **Horizontal Scaling:** Adding more servers or instances to handle
    increased traffic.

**Example:** If website traffic increases, we can add more EC2 instances
using an Auto Scaling Group.

## High Availability

High Availability means designing an application or system to remain
accessible and operational with minimal downtime, even if one component
fails.

**Example:** Run EC2 instances in multiple Availability Zones behind an
Application Load Balancer. If one Availability Zone becomes unavailable,
traffic can be handled by healthy instances in another AZ.

------------------------------------------------------------------------

# Amazon EC2

Amazon EC2 (Elastic Compute Cloud) is an AWS service that allows us to
create and launch virtual servers in the cloud. These virtual servers
are called EC2 instances and are used to run applications, host
websites, and perform computing tasks.

**Real-life example:** A company wants to host a website. Instead of
purchasing a physical server, it can launch an EC2 instance on AWS,
install a web server such as Nginx, and host the website.

## Amazon Machine Image (AMI)

An AMI is a template that contains the information required to launch an
EC2 instance, such as an operating system, software, and configurations.

**Example:** To launch an Ubuntu EC2 instance, select an Ubuntu AMI.

## Instance Type

An instance type defines the hardware resources available to an EC2
instance, such as CPU, RAM, storage, and networking capacity.

**Example:** `t2.micro` provides a smaller amount of CPU and memory and
can be suitable for basic workloads.

## Key Pair

A Key Pair is used to securely connect to an EC2 instance. It consists
of a public key and a private key.

-   The public key is stored on the EC2 instance.
-   The private key is kept securely by the user.

**Example:** Use an SSH private key (`.pem` file) to connect to a Linux
EC2 instance.

## Security Group

A Security Group is a virtual firewall that controls incoming and
outgoing network traffic for an EC2 instance.

Examples of commonly used ports:

  Port   Protocol / Use
  ------ ----------------
  22     SSH
  80     HTTP
  443    HTTPS

## Network ACL (NACL)

A Network ACL is a security layer in an AWS VPC that controls incoming
and outgoing network traffic at the subnet level. It allows or denies
traffic based on configured rules.

**Example:** A subnet's NACL can be configured to allow HTTP (port 80)
and HTTPS (port 443), while denying SSH (port 22).

## EBS (Elastic Block Store)

Amazon EBS is a block storage service that provides persistent storage
for EC2 instances.

It can store operating systems, applications, and data. EBS data
generally remains available when an EC2 instance is stopped.

**Example:** Attach an EBS volume to an EC2 instance to store
application files and database data.

## Elastic IP

An Elastic IP is a static public IPv4 address provided by AWS that can
be associated with an EC2 instance or other supported resources.

It can help maintain the same public IP address when an instance is
stopped and started again.

**Example:** Use an Elastic IP when a website hosted on EC2 needs a
consistent public IP address.

## Auto Scaling Group (ASG)

An Auto Scaling Group automatically increases or decreases the number of
EC2 instances based on application demand and configured scaling
policies.

It helps maintain application availability and handle changing traffic.

**Example:** A website normally runs on two EC2 instances. When traffic
increases, Auto Scaling can launch additional instances to handle the
workload.

## EC2 Purchasing Options

### 1. On-Demand Instances

On-Demand Instances allow us to use EC2 without a long-term commitment.
We pay for the compute capacity we use.

**Example:** Using an EC2 instance for testing a project.

### 2. Spot Instances

Spot Instances use spare AWS capacity at a lower price. AWS can
interrupt them when it needs the capacity back.

**Example:** Running fault-tolerant temporary tasks or batch jobs.

### 3. Reserved Instances

Reserved Instances provide discounted pricing in exchange for a one-year
or three-year commitment, subject to the offering's terms.

**Example:** Workloads that are expected to run consistently for a long
period.

------------------------------------------------------------------------

# Amazon S3

Amazon S3 (Simple Storage Service) is an object storage service provided
by AWS. It allows us to store and retrieve data such as files, images,
videos, backups, and application logs.

## Why Do We Use S3?

We use S3 to store and manage large amounts of data. It provides high
durability, scalability, and a range of storage options for different
access and cost requirements.

**Examples:** Website images, application backups, log files, and
documents.

## S3 Bucket

An S3 Bucket is a container in Amazon S3 used to store objects such as
files, images, videos, and backups.

Each bucket name must be globally unique within the AWS partition.

## Versioning in S3

Versioning is an S3 feature that allows us to keep multiple versions of
the same object in a bucket. It helps recover accidentally deleted or
overwritten files.

**Example:** Upload `app.txt`, then upload an updated file with the same
name. With versioning enabled, S3 can retain both versions.

## S3 Storage Classes

S3 Storage Classes provide different storage options based on data
access frequency, retrieval requirements, and cost.

  -----------------------------------------------------------------------
  Storage Class                       Typical Use
  ----------------------------------- -----------------------------------
  S3 Standard                         Frequently accessed data

  S3 Intelligent-Tiering              Data with changing or unknown
                                      access patterns

  S3 Standard-IA                      Infrequently accessed data

  S3 One Zone-IA                      Infrequently accessed data stored
                                      in one Availability Zone

  S3 Glacier Instant Retrieval        Archive data that needs fast
                                      retrieval

  S3 Glacier Flexible Retrieval       Archive data with flexible
                                      retrieval time

  S3 Glacier Deep Archive             Long-term archival at very low
                                      storage cost
  -----------------------------------------------------------------------

## Difference Between S3 and EBS

  -----------------------------------------------------------------------
  S3                                  EBS
  ----------------------------------- -----------------------------------
  Object storage                      Block storage

  Stores objects such as files        Stores data in blocks

  Accessed through APIs, HTTP, or AWS Attached to EC2 as a storage volume
  tools                               

  Commonly used for backups, images,  Commonly used for operating
  and logs                            systems, applications, and
                                      databases

  Designed for highly scalable object Designed for low-latency block
  storage                             storage
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# AWS IAM

IAM (Identity and Access Management) is an AWS service used to securely
manage users, groups, roles, and permissions to access AWS resources.

It helps control who can access AWS services and what actions they can
perform.

## IAM User

An IAM User represents an individual person or application that needs
access to AWS resources.

An IAM user can have credentials such as a console password or access
keys.

**Example:** A developer has an IAM user with permission to access EC2.

## IAM Group

An IAM Group is a collection of IAM users. We can attach permissions to
a group, and its users receive the permissions granted through that
group.

**Example:** Create a `Developers` group and give it permission to
access EC2. Users in that group receive the group's permissions.

## IAM Role

An IAM Role is an identity in AWS that provides temporary permissions to
trusted users, applications, or AWS services to access AWS resources
without requiring permanent access keys.

### Real-life example: EC2 accessing S3

Suppose an EC2 instance needs to access files stored in an S3 bucket.

**Without an IAM Role:** - Someone might store AWS access keys on the
EC2 instance. - This creates a security risk if the keys are exposed.

**With an IAM Role:** 1. Create an IAM Role. 2. Give it permission to
read files from the required S3 bucket. 3. Attach the role to the EC2
instance. 4. EC2 can access S3 using temporary credentials provided for
the role.

## Difference Between IAM Role and IAM User

An IAM User is an identity generally created for a person or application
and can have long-term credentials. An IAM Role is an identity that is
assumed to obtain temporary security credentials.

  -----------------------------------------------------------------------
  IAM User                            IAM Role
  ----------------------------------- -----------------------------------
  Represents a person or application  Represents a set of assumable
  identity.                           permissions.

  Can have long-term credentials.     Provides temporary credentials when
                                      assumed.

  Example: A developer signing in to  Example: An EC2 instance accessing
  AWS.                                S3.
  -----------------------------------------------------------------------

## AWS STS

AWS STS (Security Token Service) provides temporary security credentials
to users, applications, and AWS services.

These credentials include: - Access Key ID - Secret Access Key - Session
Token

**Example:** An EC2 instance uses an attached IAM Role and receives
temporary credentials to access an S3 bucket.

------------------------------------------------------------------------

# Amazon VPC

Amazon VPC (Virtual Private Cloud) is a logically isolated virtual
network in AWS where we can launch and manage resources such as EC2
instances and RDS databases.

We can control IP address ranges, subnets, route tables, and network
access.

## VPC Components

  -----------------------------------------------------------------------
  Component                           Easy Explanation
  ----------------------------------- -----------------------------------
  VPC                                 Your private network in AWS

  Subnet                              Divides a VPC IP range into smaller
                                      networks

  Public Subnet                       A subnet whose route table has a
                                      route to an Internet Gateway

  Private Subnet                      A subnet without a direct route to
                                      an Internet Gateway

  Internet Gateway (IGW)              Enables internet communication for
                                      resources with suitable routing and
                                      public addressing

  NAT Gateway                         Allows private subnet resources to
                                      initiate outbound internet
                                      connections

  Route Table                         Controls where network traffic goes

  Security Group                      Controls inbound and outbound
                                      traffic at the
                                      resource/network-interface level

  Network ACL                         Controls traffic at the subnet
                                      level

  CIDR                                Defines an IP address range
  -----------------------------------------------------------------------

## Public vs Private Subnet

A **public subnet** has a route to an Internet Gateway. A resource in it
also needs a suitable public IP address and security rules to
communicate directly with the internet.

A **private subnet** does not have a direct route to an Internet
Gateway. It can use a NAT Gateway for outbound internet access.

## Internet Gateway (IGW)

An Internet Gateway is a VPC component that allows communication between
resources in a VPC and the internet when routing, public addressing, and
security rules are configured appropriately.

## NAT Gateway

A NAT Gateway allows instances in a private subnet to access the
internet for updates and downloads without allowing unsolicited inbound
internet connections to those instances.

## Route Table

A Route Table contains rules that decide where network traffic should
go.

Examples:

-   `0.0.0.0/0 → Internet Gateway` for internet routing from a public
    subnet.
-   `0.0.0.0/0 → NAT Gateway` for outbound internet access from a
    private subnet.

## CIDR

CIDR stands for Classless Inter-Domain Routing. It defines the IP
address range of a network.

**Example:** `10.0.0.0/16`.

------------------------------------------------------------------------

# AWS Lambda

## What is AWS Lambda?

AWS Lambda is a serverless compute service provided by AWS that allows
us to run code without managing or maintaining servers.

We upload our code and configure a trigger. Lambda executes the code
when the configured event occurs. Billing is based on requests and
execution duration, subject to the applicable pricing model.

**In simple words (Hinglish):**

Lambda ek AWS service hai jisme hume EC2 ki tarah server create, manage
ya maintain nahi karna padta. Hum code upload karte hain aur event aane
par AWS automatically code execute karta hai.

## Real-life Example: Processing an S3 Upload

Suppose a company stores files in an S3 bucket and wants to
automatically process each uploaded file.

How Lambda can help:

1.  A file is uploaded to S3.
2.  The S3 event triggers an AWS Lambda function.
3.  Lambda executes code, for example Python code.
4.  The function processes the file or performs the required action.

## More Real-life Examples

  -----------------------------------------------------------------------
  Scenario                            What Lambda Can Do
  ----------------------------------- -----------------------------------
  S3 file upload                      Automatically process uploaded
                                      files

  EC2 monitoring                      Run automation to stop unused EC2
                                      instances, when configured safely

  CloudWatch alarm                    Execute code in response to an
                                      alarm

  Scheduled task                      Run code on a schedule

  Cost optimization                   Identify unused AWS resources and
                                      report them
  -----------------------------------------------------------------------

## How Does AWS Lambda Work?

1.  **Trigger:** An event occurs, such as an S3 file upload.
2.  **Invocation:** The event source invokes the Lambda function.
3.  **Execution:** Lambda runs the configured code.
4.  **Action:** The function performs the required task.

**Interview tip:**\
" AWS Lambda is a serverless service that runs code in response to
events without requiring us to manage servers."

------------------------------------------------------------------------

## Quick Revision

  Topic               Key Point
  ------------------- ----------------------------------------------
  AWS                 Cloud computing platform
  Region              Geographical AWS location
  Availability Zone   Isolated location within a Region
  Scalability         Ability to adjust resources to workload
  High Availability   Minimize downtime through resilient design
  EC2                 Virtual server
  AMI                 Template used to launch an EC2 instance
  Security Group      Stateful virtual firewall
  NACL                Stateless subnet-level network filter
  EBS                 Block storage for EC2
  S3                  Object storage
  IAM                 Identity and access management
  IAM Role            Temporary credentials for trusted identities
  STS                 Provides temporary security credentials
  VPC                 Logically isolated virtual network
  NAT Gateway         Outbound internet access for private subnets
  Lambda              Serverless code execution

------------------------------------------------------------------------

**Note:** These notes are for interview preparation. Always check
current AWS documentation for service limits, pricing, and
implementation details.
