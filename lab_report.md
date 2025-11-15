# Lab Report: Entra Lab 02 User and Group Management

## Objective
Engineer tier identity lifecycle operations by creating users, configuring attributes, and validating static and dynamic group membership within Microsoft Entra ID. Demonstrate IAM architectural reasoning and attribute driven access control.

## Identity Creation
Two managed identities were provisioned:
- Lab2 User One (UPN: Lab2-User1...)
- Lab2 User Two (UPN: Lab2-User2...)

Both were created without roles to follow least privilege and preserve separation of duties. Auto generated passwords were used to simulate first time identity onboarding.

## Group Architecture
Three groups were created:
- Lab2-IT (assigned)
- Lab2-HR (assigned)
- Lab2-Dept-Dynamic (dynamic user membership)

Static groups test manual access assignment workflows. The dynamic group validates attribute governed identity management.

## Dynamic Membership Logic
The rule used:
(user.department -eq "IT")

Justification:
The IT department is commonly used to validate attribute based access. This rule ensures that updates to a user’s department are automatically enforced across security boundaries.

## Attribute Configuration and Validation
Department attributes were set:
- Lab2 User One: IT
- Lab2 User Two: HR

Dynamic group membership was validated through Entra’s evaluation pipeline. Only Lab2 User One populated the group.

## Licensing and Dependencies
Dynamic groups require Microsoft Entra ID P1 or P2. Tenant licensing was upgraded to P2 and assigned to Lab1 Admin. Usage location was set to United States to avoid assignment errors.

## Summary
Lab 2 successfully demonstrated identity creation, attribute configuration, static and dynamic group enrollment, licensing dependency resolution, and IAM governance operations.
