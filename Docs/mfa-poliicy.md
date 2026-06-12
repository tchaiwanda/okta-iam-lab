# MFA Policy Configuration

## Objective

Enforce multi-factor authentication for application access using Okta Authentication Policies.

## Policy

Policy Name: Any Two Factors

Rule:

- Applies to all authentication requests
- Requires two authentication factors
- Requires re-authentication every 12 hours

## Allowed Authentication Methods

Knowledge Factor:

- Password

Possession Factor:

- Okta Verify TOTP
- Okta Verify FastPass

## Security Benefits

- Prevents password-only authentication
- Reduces account takeover risk
- Supports Zero Trust principles
- Strengthens access control for enterprise applications

## Evidence

### Authentication Policy

![Authentication Policy](../screenshots/authentication-policies.png)

### Authentication Rule

![MFA Rule](../screenshots/mfa-rule.png)

### Authenticators

![Authenticators](../screenshots/mfa-authenticators.png)