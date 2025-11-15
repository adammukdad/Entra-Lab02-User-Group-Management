# Entra Lab 02 User and Group Management

## Overview
This lab focused on creating, organizing, and validating user and group identity structures within Microsoft Entra ID. Using the Lab1-Admin privileged account, two users and three security groups were created, including a dynamic membership group powered by Microsoft Entra ID P2 features. This lab demonstrates core IAM operational skills such as lifecycle management, attribute governance, and dynamic access enforcement.

## Qualified and Quantified Impact
- Created two managed identities for role based access workflows
- Implemented two static security groups and one dynamic group for automated membership
- Leveraged Microsoft Entra ID P2 to validate attribute based access control logic
- Demonstrated accurate group assignment and privileged identity operations with zero errors

## Core Objectives Met
- Created Lab2 User One and Lab2 User Two identities
- Configured departmental attributes to drive dynamic membership
- Built and validated static and dynamic security groups
- Confirmed automatic enrollment of the correct user based on department logic

## Project Structure and Tech Stack
```
Entra-Lab02-User-Group-Management/
├── README.md
├── lab_report.md
├── nist_alignment.md
└── screenshots/
    ├── Lab2_01_Entra_Home_Lab1_Admin.png
    ├── Lab2_02_Lab2UserOne_Created.png
    ├── Lab2_03_Lab2UserTwo_Created.png
    ├── Lab2_04_All_Groups_Created.png
    ├── Lab2_05_Dynamic_Group_Membership.png
    ├── Lab2_06_Lab2UserOne_Department.png
    ├── Lab2_07_Lab2UserTwo_Department.png
```

**Tools Used:** Microsoft Entra ID, Microsoft Entra ID P2, Azure Portal, Microsoft Edge, Windows PowerShell

## Evidence and Screenshots

### Entra Home Signed in as Lab1 Admin
![Lab2_01](screenshots/Lab2_01_Entra_Home_Lab1_Admin.png)
*Lab1 Admin accessing Entra ID to begin Lab 2.*

### Lab2 User One Created
![Lab2_02](screenshots/Lab2_02_Lab2UserOne_Created.png)
*Successful creation of Lab2 User One.*

### Lab2 User Two Created
![Lab2_03](screenshots/Lab2_03_Lab2UserTwo_Created.png)
*Successful creation of Lab2 User Two.*

### All Groups Created
![Lab2_04](screenshots/Lab2_04_All_Groups_Created.png)
*Static and dynamic groups added for Lab 2.*

### Dynamic Group Membership Validation
![Lab2_05](screenshots/Lab2_05_Dynamic_Group_Membership.png)
*Lab2 User One correctly placed in dynamic group after department update.*

### Department Attribute for Lab2 User One
![Lab2_06](screenshots/Lab2_06_Lab2UserOne_Department.png)
*Department set to IT for dynamic group inclusion.*

### Department Attribute for Lab2 User Two
![Lab2_07](screenshots/Lab2_07_Lab2UserTwo_Department.png)
*Department set to HR to remain outside the dynamic group.*

## Challenges and Key Lessons
- Dynamic group membership requires correct licensing and usage location configuration
- Attribute governance directly impacts automated access workflows
- Static groups provide predictable control while dynamic groups scale identity operations
- User object attributes must be configured before validating dynamic membership

## Key Takeaway for Hiring Managers
This lab demonstrates practical identity and access management skills using Microsoft Entra ID. It shows the ability to create and manage user identities, implement structured access models, and validate attribute driven security logic using enterprise grade tools.

## Author
**Adam Mukdad**  
Chicago, IL  
Email: AdamMukdad97@gmail.com  
GitHub: https://github.com/adammukdad  
LinkedIn: https://linkedin.com/in/adammukdad
