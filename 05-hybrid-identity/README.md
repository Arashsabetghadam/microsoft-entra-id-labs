# Lab 05: Hybrid Identity

## Goal
Understand hybrid identity: how on-premises Active Directory connects to Microsoft Entra ID, and which sign-in method fits which requirement.

## What I did
- Reviewed the Entra Connect Sync status in my tenant (not installed, sync has never run)
- Verified all 9 users are cloud-only (On-premises sync: No)
- Compared the hybrid sign-in methods: password hash synchronisation (PHS), pass-through authentication (PTA) and federation with AD FS
- Compared Entra Connect Sync with Entra Cloud Sync, including writeback support per capability

## Result
My tenant is cloud-only by design, and I can explain the source of authority for synchronised objects and choose a sign-in method based on requirements.

## What I learned
- For synchronised objects, on-premises AD remains the source of authority; attributes are changed in AD, not in the portal
- PHS authenticates in the cloud and survives an on-premises outage
- PTA validates passwords on-premises, but an agent or site outage breaks sign-in
- Writeback is not one feature: password and group writeback are supported in Cloud Sync, device writeback points to Cloud Kerberos trust

## Next Step
- This lab currently documents a cloud-only tenant. As the project progresses, a Windows Server with AD will be added and synchronization to Entra ID will be configured and documented here, including the chosen sign-in and filtering scope.

## Screenshots
See the screenshots folder in this lab.
