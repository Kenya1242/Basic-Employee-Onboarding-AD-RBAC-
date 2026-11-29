# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
Northstar Medical Group (NMG), a healthcare organization, relied on an MSP that left its Active Directory environment disorganized and undocumented. Users were added manually with no naming convention, no OU structure, and inconsistent group memberships; some people held excess permissions while others lacked what they needed. Departed employees' accounts were sometimes left active for months, and new hire access took days because no process existed. An audit would have exposed these gaps, creating HIPAA compliance exposure and the risk of significant fines.

## Solution Overview
I rebuilt Northstar's identity infrastructure from scratch, creating the NMG.com domain on Windows Server and promoting a domain controller. I designed a department based Organizational Unit (OU) for 4 business units (Finance, IT, HR & Operations), then created security groups mapped to each department. I implemented a flat Role Based Access Control (RBAC) model so access is granted through group memebership, never to individual users. I provisioned 15 user accounts with standardized SAMAccountName and UPN formatting and consistent attributes, placing each user in the correct OU and group at creation. I documented the process so onboarding is repeatable and audit ready.

## Video Walkthrough
[Add your video walkthrough link placeholder here. You will record this tomorrow and update this link so visitors can see a live demonstration of your lab environment.]

## Tools Used
* Windows Server
* Active Directory Domain Services
* Active Directory Users and Computers
* VirtualBox
* Command Prompt
* GitHub

## Project Timeline
* Day 1: Built the NMG.com domain and promoted the domain controller as the foundation for all identity services
* Day 2: Designed the OU structure and security groups to mirror Northstar's departments
* Day 3: Provisioned users with standardized naming and mapped each to the correct group under the RBAC model
* Day 4: Diagnosed and resolved incident NMG-0047, a high priority access for a new HR Payroll specialist. Traced the Access Denied errors and multi cause identity issue: e.g., incorrect OU placement and missing security group membership. Corrected both, verified access and documented the solution.
* Day 5: Documented the build and packaged the case study

## Key Accomplishments
* Built NMG.com domain from scratch, replacing an unmanaged MSP environement
* Designed a department based OU and security group structure aligned to least privilege and HIPAA expectations
* Diagnosed and resolved high priority incident NMG-0047, by correcting a user's misplaced OU and group membership.
