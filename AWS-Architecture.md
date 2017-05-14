# PHSS Cloud Architecture

## AWS Services
- RDS (PostgreSQL)
    - Hymn data (songs, titles, verses, metadata)
    - User accounts
        - PHSS Roles
        - Authentication Federations (Google, Yahoo, Github, Facebook, etc.)
    - Organizations
        - Authentication Federations (ADFS, SAML, OAUTH, etc.)
    - Group Roles
- Simple AD
    - User accounts
        - Account information
        - Authentication
        - Password management
        - Expiration
    - Organizations
        - Expiration
    - Groups
- S3: Hymn images
- EC2: Web Application Layer
    - Amazon Linux
    - Apache httpd
    - PHP5.6+
        - php-pgsql
        - php-ldap
- S3-RRS: Generated presentations
- ELB: Front-End Load Balancing
- CloudFront: Content Distribution

## Web Flow
1. User connects to ELB, gets redirected to EC2
2. Login page is displayed
3. User enters credentials, which are validated against Simple AD.
    1. If organization or user has configured authentication federation, authentication is passed to configured provider.
4. Authentication succeeds, user is brought to home page
5. User searches for songs, which queries RDS database
6. Results are returned, user selects song, again querying RDS
7. User repeats 5 & 6 for desired songs
8. User generates the presentation, which grabs all of the required images from the s3 bucket.
9. User retrieves the presentation using one of following methods
    1. If user has selected downloading a PPTX presentation, then PHPOffice generates the presentation and saves it to the phss-generated bucket, and then browser is redirected to the download location.
    2. If user has selected Google Slides, the Google Slides API is used to generate the presentation and save it in the user's Google Drive.
    3. If user has selected OneDrive, PHPOffice generates the presentation in phss-generated and then sends it back to the browser which then sends the presentation to OneDrive.
    4. If user has selected downloading a PDF presentation, PHP generates a PDF presentation and saves it to the phss-generated bucket, and then the browser redirects to the download location.