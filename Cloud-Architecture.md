# PHSS Cloud Architecture

## AWS Services
- RDS (PostgreSQL): Hymn data.
- Simple AD: User accounts and groups.
- S3: Hymn images
- DynamoDB: Hymn image metadata
- Lambda: REST API -> PostgreSQL DB
- EC2: Web Application Layer
- S3-RRS: Generated presentations