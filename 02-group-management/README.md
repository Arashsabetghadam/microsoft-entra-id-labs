# Lab 02: Group Management

## Goal
Use security groups to organise access by department instead of assigning access user by user.

## What I did
- Created security group SG-HR and added the HR test user
- Created security group SG-Finance and added the Finance test user
- added myself as group owner to test delegated group management (an owner is optional and can be, for example, the department manager)

## Result
Department access can now be granted to SG-HR and SG-Finance as groups.

## What I learned
- Groups are the unit of access assignment; users join and leave, the group stays
- A dynamic membership group based on the department attribute needs Entra ID P1 (parked for the trial period)

## Screenshots
See the screenshots folder in this lab.
