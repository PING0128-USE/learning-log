# INC0010342: New starter can't open Finance shared folder

**Level:** 2 · **Priority:** P3 · **Area:** Active Directory, file share permissions · **Date:** Dec 2026

## Issue
A new Accounts Payable officer (two weeks in the team) got *"You don't have permission to access this folder"* when opening the Finance drive. Her team lead could open it from his desk.

## Troubleshooting
1. Same team, same folder, one user denied → most likely a **permissions** issue, not a network or server problem.
2. Verified the caller's identity (employee ID) before looking at any access change.
3. Compared the two users in **ADUC → Properties → Member Of**:
   - Team lead: Domain Users, AP-Team, **FS-Finance-RW**
   - New starter: Domain Users, AP-Team
4. The Finance folder's NTFS permissions are granted to groups (FS-Finance-RW = read/write, FS-Finance-RO = read only), so the missing group membership explains the error.

**Root cause:** the new starter was never added to the Finance file share group.

## Resolution
1. Emailed her manager to request approval and asked whether she needs read-only or read/write access.
2. Manager replied in writing: **read/write** is needed for her role. Approval attached to the ticket.
3. In ADUC, added the user to **FS-Finance-RW** (Member Of → Add → Check Names → OK).
4. First test still failed: the user's logon token still had her old group list. Asked her to **sign out and back in**.
5. User confirmed she can open and save files in the Finance drive.

## Resolution notes (as written in the ticket)
> User unable to access Finance drive (new starter in AP).
> Cause: not a member of FS-Finance-RW group.
> ID verified. Approval received from manager (email attached). Added user to FS-Finance-RW in AD. User signed out/in to refresh permissions.
> User confirmed can open and save files. Resolved.

## What I learned
- **Permissions go to groups, users go into groups** (AGDLP). The service desk changes group membership, not the folder's permissions.
- **Least privilege:** read/write and read-only are separate groups. Give only what the role needs, and ask when the request doesn't say.
- **Never add access just because the user asks.** Sensitive data needs written approval from the manager or data owner, recorded on the ticket for audits.
- **Group changes need a fresh logon** (new Kerberos token) before they take effect.
- A licence (e.g. Microsoft 365 E3) lets a user use a service; a permission controls what they can access. They are different things.
