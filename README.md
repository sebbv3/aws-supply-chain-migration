# AWS Supply Chain Application Migration

## Project Overview

This project demonstrates the design and partial implementation of an AWS cloud architecture for migrating an on-premises supply chain application hosted on VMware virtual machines.

The application supports inventory management, product information, dealer operations, sales reporting, and bulk data uploads.

The objective is to create a secure, cost-conscious, reliable, and maintainable AWS environment while minimizing changes to the existing application.

## Business Requirements

- Support approximately 100 employees.
- Operate primarily Monday through Friday, 9:00 AM–5:00 PM.
- Protect business data and restrict unauthorized access.
- Support relational database workloads and bulk file uploads.
- Maintain reliable storage and database backups.
- Allow future scalability as the business grows.
- Minimize infrastructure and operational costs.

## Migration Strategy – Replatform

The selected migration strategy is **Replatform**, one of the AWS 7 Rs migration strategies.

This approach moves the application to AWS while introducing selected managed services and operational improvements without requiring a complete application redesign.

Key decisions:

- Migrate the application hosting environment to Amazon EC2.
- Use Amazon RDS for PostgreSQL instead of managing a database directly on a virtual machine.
- Use Amazon S3 for bulk upload storage.
- Use AWS Lambda for event-driven upload processing.
- Automate EC2 operating hours using Amazon EventBridge Scheduler.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Isolated network environment |
| Amazon EC2 | Application hosting |
| Amazon EBS | Encrypted EC2 storage |
| Amazon RDS PostgreSQL | Managed relational database |
| Amazon S3 | Bulk upload storage |
| AWS Lambda | Event-driven processing |
| Amazon EventBridge Scheduler | Automated EC2 start and stop |
| AWS IAM | Roles and access permissions |
| Security Groups | Network access control |
| Amazon CloudWatch | Logging and monitoring capabilities |

## Architecture Design

**AWS Region:** US East (N. Virginia) – `us-east-1`

The architecture includes a VPC with public and private subnets across two Availability Zones.

The EC2 application instance is deployed in a private subnet. Amazon RDS PostgreSQL provides managed relational database storage.

An S3 bucket stores bulk-upload files and triggers an AWS Lambda function when new objects are uploaded.

EventBridge Scheduler controls the EC2 instance's operating schedule.

The architecture diagram is available in the `architecture/` directory.

## Implementation

### 1. Networking and Security

- Created a dedicated VPC (`10.0.0.0/16`).
- Configured public and private subnets.
- Configured security groups.
- Deployed EC2 in a private subnet.
- Configured IAM permissions for EC2 management.
- Enabled encryption for EC2 storage.

### 2. Application Infrastructure

- Launched an Amazon EC2 `t3.micro` instance.
- Configured a 20 GiB encrypted gp3 EBS volume.
- Created an Amazon RDS PostgreSQL `db.t3.micro` database.
- Selected a Single-AZ deployment for cost efficiency.
- Enabled database encryption and seven-day automated backups.

### 3. Bulk Upload Storage

- Created the S3 bucket `supplychain-uploads-2026-sebb`.
- Created the `bulk-updates/` folder.
- Blocked public access.
- Enabled server-side encryption using SSE-S3.

### 4. AWS Lambda

- Created the `SupplyChain-BulkProcessor` Lambda function.
- Configured an S3 event trigger.
- Successfully tested the Lambda function's basic response.

**Implementation limitation:** The Lambda function currently demonstrates event handling. Complete file parsing and insertion into PostgreSQL have not been implemented or verified.

### 5. EC2 Scheduling Automation

Configured Amazon EventBridge Scheduler:

| Schedule | Time | Days |
|---|---|---|
| EC2 Start | 9:00 AM | Monday–Friday |
| EC2 Stop | 5:00 PM | Monday–Friday |

Timezone: `America/Toronto`

IAM permissions include `ec2:StartInstances` and `ec2:StopInstances`.

Both schedules were created and enabled. Successful execution at their scheduled times has not yet been verified.

## Security Considerations

- Private subnet placement for the application instance.
- IAM role-based permissions.
- Security groups for traffic restrictions.
- Encryption at rest for EBS, RDS, and S3.
- S3 public access blocked.
- Automated database backups.

## Cost Optimization

The architecture prioritizes affordable infrastructure suitable for a small business workload.

Cost-conscious decisions include:

- Small EC2 and RDS instance sizes.
- Single-AZ RDS deployment.
- EventBridge scheduling to reduce unnecessary EC2 runtime.
- Managed services to reduce operational overhead.

**Note:** RDS, storage, and networking resources may continue generating charges even when EC2 is stopped.

## Testing and Validation

The following activities were completed:

- Verified RDS reached the Available state.
- Successfully invoked the Lambda function in a basic test.
- Configured the S3 event trigger.
- Created and enabled the EC2 start and stop schedules.
- Reviewed IAM permissions for the scheduling role.
- Captured AWS Console screenshots for documentation.

End-to-end application functionality and database ingestion remain future validation tasks.

## Future Improvements

- Implement complete S3-to-Lambda-to-RDS data processing.
- Deploy and validate the actual supply chain application.
- Add CloudWatch alarms and operational monitoring.
- Evaluate Multi-AZ RDS for higher availability.
- Introduce load balancing and Auto Scaling if usage increases.
- Validate automated scheduling and disaster recovery procedures.

## Project Deliverables

- AWS architecture diagram (Draw.io and PNG).
- AWS configuration screenshots.
- Migration strategy and technical documentation.
- GitHub repository containing the project documentation.

## Conclusion

This project demonstrates a practical AWS Replatform migration approach for an on-premises supply chain application.

The resulting architecture incorporates private networking, managed database services, encrypted storage, event-driven processing capabilities, and scheduled compute operations.

The implementation provides an infrastructure foundation for a future production migration, with application deployment and end-to-end integration remaining as subsequent steps.

## Screenshots ##

<img width="1753" height="916" alt="Screenshot 2026-11-26 205758" src="https://github.com/user-attachments/assets/58f05394-1d82-49e2-b179-41fe93bdd4f2" />
<img width="2557" height="1345" alt="Screenshot 2026-11-26 205025" src="https://github.com/user-attachments/assets/57a691fb-c8f7-47c1-bc09-6e2b93184393" />
<img width="2557" height="1349" alt="Screenshot 2026-11-26 204414" src="https://github.com/user-attachments/assets/0777f434-5d35-45b7-858b-ed9d4f1b2c57" />
<img width="2559" height="1347" alt="Screenshot 2026-11-26 202859" src="https://github.com/user-attachments/assets/156c7bdf-83fd-4064-88e6-c33105281307" />
<img width="2559" height="1348" alt="Screenshot 2026-11-26 202402" src="https://github.com/user-attachments/assets/9828c1ce-1927-4c92-b2c8-74f1e274ef55" />
<img width="2559" height="1347" alt="Screenshot 2026-11-26 201909" src="https://github.com/user-attachments/assets/ef909f89-7ddf-4603-a9ad-17e3e0454423" />
<img width="2559" height="1349" alt="Screenshot 2026-11-26 201745" src="https://github.com/user-attachments/assets/63503e87-f76e-4af5-941e-5fdb1320fefd" />
<img width="2559" height="1350" alt="Screenshot 2026-11-26 201556" src="https://github.com/user-attachments/assets/8a44ec1c-5603-483d-a86b-6b7f6b31ee06" />
<img width="2553" height="1309" alt="Screenshot 2026-11-26 201415" src="https://github.com/user-attachments/assets/d59fe2e1-f945-4f43-8274-2a36bde75285" />
<img width="2559" height="1346" alt="Screenshot 2026-11-26 195227" src="https://github.com/user-attachments/assets/f125c9ac-30b1-4050-9090-1d3302459ef0" />
<img width="2558" height="1343" alt="Screenshot 2026-11-26 194601" src="https://github.com/user-attachments/assets/5298108d-ee96-499a-b8dc-33727138e6be" />
<img width="2559" height="1345" alt="Screenshot 2026-11-26 194142" src="https://github.com/user-attachments/assets/39b4ceba-caff-4258-8f6c-b33dfcd40636" />
<img width="2553" height="1305" alt="Screenshot 2026-11-26 193925" src="https://github.com/user-attachments/assets/82ae1118-1969-4741-9b57-c6b7d27cbc5b" />
<img width="2559" height="1310" alt="Screenshot 2026-11-26 192752" src="https://github.com/user-attachments/assets/72b853ef-33c0-4a28-adce-7ff6c01f31f0" />
<img width="2555" height="1307" alt="Screenshot 2026-11-26 192644" src="https://github.com/user-attachments/assets/c09d0c9b-08d9-4279-bb7d-f6600ecf3f45" />
<img width="2559" height="1306" alt="Screenshot 2026-11-26 192359" src="https://github.com/user-attachments/assets/0a2a022b-5cb1-44b9-b32c-e75706ca7094" />
<img width="2556" height="1309" alt="Screenshot 2026-11-26 192103" src="https://github.com/user-attachments/assets/b566c778-d36b-44c2-9be6-511232278c59" />
<img width="2559" height="1312" alt="Screenshot 2026-11-26 191719" src="https://github.com/user-attachments/assets/67ec4d99-2f61-4088-819f-8253174b4161" />
<img width="2554" height="1307" alt="Screenshot 2026-11-26 191150" src="https://github.com/user-attachments/assets/d08e2010-d049-47c7-8244-a0b476261d5c" />
