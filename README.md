# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
Northstar Medical Group (NMG), a healthcare organization, relied on an MSP that left its Active Directory environment disorganized and undocumented. Users were added manually with no naming convention, no OU structure, and inconsistent group memberships; some people held excess permissions while others lacked what they needed. Departed employees' accounts were sometimes left active for months, and new hire access took days because no process existed. An audit would have exposed these gaps, creating HIPAA compliance exposure and the risk of significant fines.

## Solution Overview
I rebuilt Northstar's identity infrastructure from scratch, creating the NMG.com domain on Windows Server and promoting a domain controller. I designed a department based Organizational Unit (OU) for 4 business units (Finance, IT, HR & Operations), then created security groups mapped to each department. I implemented a flat Role Based Access Control (RBAC) model so access is granted through group memebership, never to individual users. I provisioned 15 user accounts with standardized SAMAccountName and UPN formatting and consistent attributes, placing each user in the correct OU and group at creation. I documented the process so onboarding is repeatable and audit ready

## Video Walkthrough
[Add your video walkthrough link placeholder here. You will record this tomorrow and update this link so visitors can see a live demonstration of your lab environment.]

## Tools Used
* Windows Server
* Active Directory Domain Services
* VirtualBox
* UTM
* RBAC
* GitHub

## Project Timeline
* Day 1: Domain creation and domain controller promotion
* Day 2: Organizational unit and security group design
* Day 3: User provisioning and RBAC implementation
* Day 4: Incident response and resolution (NMG-0047)
* Day 5: Documentation and case study packaging

## Key Accomplishments
* Built NMG.com domain from scratch
* [Add your second key accomplishment here]
* [Add your third key accomplishment here]
