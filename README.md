# Fix: OneDrive / Microsoft 365 sign-in fails after a disk swap (Error 2150171662 / sub status 6008 / 0x8029040E)

If you replaced your PC's hard drive or SSD (keeping the same Windows
installation/profile) and now can't sign in to OneDrive, Teams, or Outlook with
a work or school (Microsoft 365 / Entra ID) account — even though the same
account works fine in a browser — this guide is for you.

## Symptoms

- OneDrive shows:
  ```
  Something went wrong. [xxxxx]
  Message: The credential is invalid. Unexpected sub status (6008).
  Code: 2150171662
  ```
- Adding a work/school account under **Settings → Accounts → Access work or
  school** fails immediately with error `0x80180003`.
- The account works fine when you sign in via a web browser (office.com).
- `dsregcmd /status` shows `AzureAdPrt: NO`.
- The `Microsoft-Windows-AAD/Operational` event log shows:
  ```
  Error: 0xCAA5001C Token broker operation failed.
  Operation: GetTokenSilently, Error: 0x8029040E
  "Attempted to import/load a key under the wrong parent storage"
  ```
  (also seen as `NTE_BAD_KEY_STATE` / `0x8009030B`)

If any of this matches, see [TECHNICAL.md](TECHNICAL.md) for the full
explanation of why this happens. The fix below resolves it.

## The Fix

> **Why this works:** your Windows profile has a "Workplace Join" registration
> pointing at a sign-in key (NGC key) that's bound to your TPM chip. After a
> disk swap, that key no longer exists, but the registration still points at
> it. Removing and re-adding the account forces Windows to generate a brand
> new key bound to your current TPM.

1. **Disconnect the broken work/school account**
   Settings → Accounts → Access work or school → select the account →
   **Disconnect**.

2. **Reboot your PC.**
   (This clears any pending TPM state from step 1.)

3. **Re-add the account**
   Settings → Accounts → Access work or school → **Connect** → sign in with
   the same account again.
   This re-creates the Workplace Join registration with a fresh, valid,
   TPM-bound key.

4. **Sign in to Teams or OneDrive again** with that account. The
   `0x8029040E` / `6008` error should now be gone.

5. **If you have a second work/school account** that you couldn't add before,
   add it now (Settings → Accounts → Access work or school → Connect). It
   should succeed now that the device has a valid signing key.

## Still not working?

- Confirm step 1 actually worked: run `dsregcmd /status` in a normal
  (non-admin) PowerShell — it should show `WorkplaceJoined: NO` before you
  reboot and re-add the account.
- Make sure you ran `dsregcmd /status` from a **regular, non-elevated**
  PowerShell window — running it elevated can show a different user context.
- See [TECHNICAL.md](TECHNICAL.md) for the full diagnostic process and
  alternative checks (event logs, NGC key search, etc.) if you want to confirm
  this is really the same root cause before trying the fix.

## Related error codes / messages (for search)

`2150171662` · `sub status 6008` · `0x80180003` · `0x8029040E` ·
`0xCAA5001C` · `NTE_BAD_KEY_STATE` · `0x8009030B` · `GetTokenSilently` ·
`NgcHelper::SignWithSymmetricPopKey` · "Attempted to import/load a key under
the wrong parent storage" · OneDrive "Noget gik godt... Noget gik galt" ·
AzureAdPrt: NO · Workplace Join after disk swap · Windows Hello for Business
orphaned key
