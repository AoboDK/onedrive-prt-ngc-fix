# Technical deep dive: root cause and diagnosis

This document explains *why* the fix in [README.md](README.md) works, and how
to diagnose the issue yourself if you want to confirm it before applying the
fix.

## Background

Windows ties each user's sign-in identity to a **TPM (Trusted Platform
Module)** chip on the motherboard via a "Windows Hello for Business" key,
internally called an **NGC key**. This key is used to digitally sign every
request for a fresh authentication token (a "PRT" — Primary Refresh Token)
from Microsoft's Web Account Manager (WAM), which OneDrive, Teams, Outlook,
and other Microsoft 365 apps all rely on for silent sign-in.

## Root cause

A disk swap (new drive, same Windows installation/user profile) keeps the
**Workplace Join registration metadata** — stored in the user profile /
registry — but the **NGC key material itself**, which is bound to the TPM (or
TPM-backed storage), is gone or no longer matches.

The profile still *remembers* it has an NGC key tied to its Workplace Join
registration, but the actual key doesn't exist anymore. Every new token
request — for **any** account on the device — fails signing with:

```
Error: 0xCAA5001C Token broker operation failed.
Operation name: GetTokenSilently, Error: 0x8029040E
Description: "Attempted to import/load a key under the wrong parent storage"
Exception of type 'NGCException' at NgcHelper::SignWithSymmetricPopKey
```

This is also surfaced elsewhere as `NTE_BAD_KEY_STATE` / `0x8009030B`.

### Why it affects accounts differently

- **An account you try to add fresh** fails immediately with `0x80180003`
  (a generic wrapper error) — any *new* token request immediately hits the
  broken signing key.
- **An account that was already signed in before the disk swap** may keep
  working in OneDrive for a while — it's coasting on an **old cached refresh
  token** issued before the swap, and never needs to sign a *new* request.
  `dsregcmd /status` will still show `AzureAdPrt: NO` for it, though.

## Diagnostic trail

These are the steps used to isolate the root cause, in order of "cheapest /
most likely" to "most specific":

1. **`OneDrive.exe /reset`**
   Resets OneDrive's own sync engine and account-link cache. Rules out a
   simple OneDrive-side cache problem.
   *If this fixes it, you don't have this issue — stop here.*

2. **Sign in via a browser** (office.com) with the affected account.
   If this works, the account/tenant is healthy and the problem is **local to
   the PC**, not a disabled account or Conditional Access policy.

3. **Clear the WAM token broker cache** (rename, don't delete, for safety):
   ```powershell
   %LOCALAPPDATA%\Microsoft\TokenBroker\Cache
   %LOCALAPPDATA%\Microsoft\IdentityCache\1
   ```
   If this doesn't help either, it's not a simple stale-token-cache issue.

4. **Check Entra (Azure AD) sign-in logs** (Entra admin center → Sign-in
   logs, or export and inspect). If the failed OneDrive/Teams sign-in attempt
   **does not appear at all** — while other app sign-ins from the same device
   succeed with `conditionalAccessStatus: notApplied` — that proves the
   failure happens **before the request ever leaves the device**. This rules
   out tenant-side causes (Conditional Access, disabled account, blocked
   sign-in) entirely.

5. **Check device registration state**:
   ```powershell
   dsregcmd /status
   ```
   Look for:
   - `WorkplaceJoined: YES` for a tenant, but `AzureAdPrt: NO`
   - A specific `NgcKeyId` referenced under the work account section

6. **Try adding the second/new account** via Settings → Accounts → Access
   work or school → Connect. An immediate `0x80180003` error is a strong
   signal of a broken local signing key (rather than a per-account problem).

7. **Check the `Microsoft-Windows-AAD/Operational` event log** around the
   time of the failed attempt:
   ```powershell
   Get-WinEvent -LogName "Microsoft-Windows-AAD/Operational" -MaxEvents 20 |
     Select-Object TimeCreated, Id, LevelDisplayName, Message | Format-List
   ```
   The `0x8029040E` / "wrong parent storage" error here is the definitive
   signal — this confirms a broken NGC key.

8. **(Optional) Confirm the key is actually missing.** Search for the NGC key
   referenced in step 5:
   ```powershell
   Get-ChildItem "C:\Windows\ServiceProfiles\LocalService\AppData\Local\Microsoft\Ngc" -Force -Recurse
   certutil -csp "Microsoft Platform Crypto Provider" -key
   reg query "HKLM\SOFTWARE\Microsoft\Cryptography" /s /f "<NgcKeyId from step 5>"
   ```
   If none of these find the key ID from step 5, the registration is
   pointing at a key that no longer exists — confirming the orphaned-key
   diagnosis.

## Why the fix works

Disconnecting the Workplace Join account (Settings → Accounts → Access work
or school → Disconnect) removes the stale registration, including the
dangling pointer to the missing NGC key. After a reboot (to clear any pending
TPM state — check with `Get-Tpm`, look for `RestartPending: True`),
re-adding the account via **Connect** re-creates the Workplace Join
registration **with a brand-new NGC key freshly bound to the current TPM**
(`TpmProtected: YES`).

Once a valid signing key exists, *all* WAM token requests — for every account
on the device — can be signed correctly, which fixes both:
- the inability to add a new work/school account (`0x80180003`), and
- the OneDrive `sub status 6008` / `2150171662` error for existing accounts.

## Things that did *not* fix it (saved for reference)

- `OneDrive.exe /reset`
- Clearing `%LOCALAPPDATA%\Microsoft\TokenBroker\Cache` and
  `%LOCALAPPDATA%\Microsoft\IdentityCache\1`
- `dsregcmd /leave` run from an **elevated** PowerShell window — this appears
  to operate on a different user context (the elevated/admin token) than the
  signed-in user's profile that actually owns the Workplace Join
  registration, so it had no effect. Use the GUI disconnect (Settings →
  Accounts → Access work or school → Disconnect) instead, or run
  `dsregcmd /leave` from a **non-elevated** PowerShell.
- Removing the Windows Hello PIN via Settings → Accounts → Sign-in options —
  the "Remove" button may be greyed out if the device has no other sign-in
  method configured. Setting a Windows password as a fallback sign-in method
  first may be required before this option becomes available (not needed if
  you use the disconnect/reboot/reconnect fix above).

## Environment this was observed on

- Windows 11
- Two Microsoft 365 / Entra ID tenants, each with one user account registered
  via Workplace Join (Settings → Accounts → Access work or school)
- TPM 2.0, `KeyProvider: Microsoft Platform Crypto Provider`
