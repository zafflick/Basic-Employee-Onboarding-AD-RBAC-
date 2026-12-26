# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
The problem addressed in this project involved a fictional, rapidly growing healthcare organization called Northstar Medical Group. Initially, the company outsourced its Identity Lifecycle Management (ILM) processes to a third-party Managed Service Provider (MSP), which seemed to work well during its early stages of growth. However, as the organization expanded, significant gaps in its identity and access management practices began to emerge.

Northstar lacked a formal Role-Based Access Control (RBAC) policy, resulting in user access being assigned on an ad-hoc basis rather than through standardized roles and permissions. Additionally, there were no established audit trails to track access changes or provide accountability. These shortcomings created security vulnerabilities, increased the risk of unauthorized access, and raised serious concerns regarding HIPAA compliance.
## Solution Overview
The solution involved developing a basic Identity Lifecycle Management (ILM) pipeline within Active Directory to standardize and streamline user provisioning. I created an RBAC matrix to establish role-based access requirements, ensuring users received only the permissions necessary for their assigned roles, following the principle of least privilege.

To validate the effectiveness of the workflow, I also simulated a provisioning error by creating a mock service ticket in which a user was incorrectly assigned an elevated level of access. This scenario allowed me to demonstrate the importance of proper access controls, identify potential gaps in the provisioning process, and reinforce the need for accurate access assignments and accountability.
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
* Developed an RBAC matrix within Active Directory to standardize user permissions and enforce the principle of least privilege, ensuring users received access based strictly on their job roles.
* Simulated an incorrect access provisioning scenario using a mock service ticket to demonstrate how unauthorized permissions could be identified, addressed, and prevented through a structured identity management workflow.
