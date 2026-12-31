# Lab 03: External Identities

## Goal
Give an external partner access as a B2B guest without creating a local account for them.

## What I did
- Invited an external user (Guest Partner) with a B2B invitation
- Reviewed the external collaboration settings that control who can invite guests
- Checked the guest account in the users list (User type: Guest)
- Hardened the external collaboration settings; guest access restricted to their own directory objects ( most restrictive )
- Limited guest invitations to users with specific admin roles only

## Result
The guest can sign in with their own identity and be granted access like any other user, while their account stays managed by their home organisation.

## What I learned
- A B2B guest is a user object in my tenant, but authentication happens with the guest's home identity provider
- External collaboration settings decide who may invite guests and which domains are allowed
- Guests should be reviewed and removed when the collaboration ends

## Screenshots
See the screenshots folder in this lab.
