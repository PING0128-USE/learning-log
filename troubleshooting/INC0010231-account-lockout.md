# INC0010231: Account locked out after leave

**Level:** 1 · **Priority:** P3 · **Area:** Active Directory · **Date:** Dec 2026

## Issue
An Accounts Payable officer returned from two weeks' leave and could not sign in. Windows said *"The password is incorrect"*, then *"The referenced account is currently locked out"*.

## Troubleshooting
1. Asked the user to try another PC → same error, so the problem is the **account**, not the computer.
2. Checked the account in **Active Directory Users and Computers**:
   - Account locked out
   - Bad password count: 5 (domain lockout threshold is 5)
   - Password last set: the Friday afternoon before her leave
3. Asked the user about it: she had been prompted to change her password just before leaving, did it in a rush and forgot the new one. She had been typing her **old** password all morning.
4. Asked whether she had shared her password with anyone (ruled out someone else causing the lockout).

**Root cause:** forgotten new password → repeated wrong attempts → account lockout policy.

## Resolution
1. Verified the caller's identity (employee ID and date of birth) before making any change.
2. In ADUC: **Reset Password** with a temporary password, ticked **Unlock the user's account** and **User must change password at next logon**, all in one step.
3. Gave the temporary password verbally (not by email, as she could not access email).
4. User signed in and set her own new password.
5. Reminded her to update the password in Outlook on her phone, otherwise the phone keeps trying the old password and locks the account again.

## Resolution notes (as written in the ticket)
> User locked out after leave, forgot new password.
> ID verified. Reset password + unlocked in AD, must change at next logon.
> User signed in OK and set own password. Advised to update password on mobile. Resolved.

## What I learned
- **Unlocking is not fixing.** Unlocking alone just lets the user lock themselves out again; the real fix was the password reset.
- **Always verify identity first.** Calling the service desk pretending to be an employee (vishing) is a common way attackers try to take over accounts. Stronger checks: call back on the number in the company directory, an MFA prompt, or confirmation from the manager.
- **Account status ≠ permissions.** Locked / disabled / expired is the account's status; permissions are what the account can access.
- Mobile devices with saved old passwords are a common cause of repeat lockouts.
