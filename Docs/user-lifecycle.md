# User Lifecycle Management

## Overview

This document demonstrates Joiner, Mover, and Leaver (JML) processes within Okta.

---

## Joiner (New Hire)

### Scenario

A new employee, Cory Baxter, joins Acme Corporation.

### Actions Performed

- Created user account
- Assigned user to Employees group
- User inherited access to Acme HR Portal through group membership

### Result

Access was provisioned automatically through role-based group assignment.

### Screenshot

![New Hire](../screenshots/cory-baxter.png)

---

## Mover (Role Change)

### Scenario

Cory Baxter is promoted from Employee to Manager.

### Actions Performed

- Removed user from Employees group
- Added user to Managers group

![Promoted](../screenshots/cory-manager.png)

### Result

Manager-level access was granted through updated group membership.

### IAM Concepts Demonstrated

- RBAC
- Least Privilege
- Access Governance

### Screenshot

![Groups](../screenshots/groups.png)

---

## Leaver (Termination)

### Scenario

David Contractor leaves the organization.

### Actions Performed

- User account deactivated
- Application access removed
- Group memberships revoked

### Result

User no longer has access to corporate resources.

### IAM Concepts Demonstrated

- Identity Lifecycle Management
- Offboarding
- Access Revocation

![alt text](../screenshots/terminated.png)