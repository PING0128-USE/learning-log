# 🎫 Service Desk Troubleshooting Practice

Simulated IT support tickets, worked through like a real service desk shift: a caller reports a problem by phone, I ask questions, guide them through checks, fix the issue and write the ticket notes.

Some tickets use a clickable simulated Windows Server desktop (Active Directory Users and Computers, a ticketing portal and a softphone) so I practise the real clicks, not just the theory.

## My approach
1. Verify the caller's identity before changing anything on their account
2. Work out the scope: is it one user, one site, or everyone?
3. Troubleshoot bottom-up (OSI model): physical → network → application
4. Fix the root cause, not just the symptom
5. Confirm with the user that everything they need is working
6. Write short, clear resolution notes: issue, cause, actions, outcome

## Tickets

| Ticket | Level | Topic | Skills |
| --- | --- | --- | --- |
| [INC0010231](INC0010231-account-lockout.md) | 1 | Account locked out after leave | Active Directory, password reset, identity verification |
| [INC0010287](INC0010287-no-network.md) | 1 | Desktop PC has no internet | Physical layer troubleshooting, wall ports, ping |
| [INC0010342](INC0010342-file-share-access.md) | 2 | New starter can't open Finance shared folder | AD security groups, NTFS permissions, approvals, least privilege |
