# Troubleshooting Network Printing on macOS

I wrote this guide for walk-in IT support. It helps technicians trace a print job from a MacBook to a shared printer and identify where it stopped.

## Start with the print queue

Open **System Settings → Printers & Scanners**, select the affected printer, and click **Open Print Queue**. Check the printer name and the status beside the job before making changes.

| What you see | What to do first |
| --- | --- |
| **Hold for Authentication** or repeated password prompts | [Check the print account](#check-the-print-account). |
| **Paused** | Click **Resume** for the printer or **Resume Job** for a single job. |
| **Offline** or **Unable to connect** | Check printer power, the Mac’s network connection, and whether the print service requires a VPN. |
| The shared printer is missing or the wrong driver is installed | [Reinstall the shared printer](#reinstall-the-shared-printer). |
| The job leaves the queue but nothing prints | [Check for a held job at the printer](#verify-the-result) before sending another copy. |

If several users can’t print to the same queue, [report the shared issue](#if-printing-still-fails) before changing individual Macs. Otherwise, [verify the result](#verify-the-result) after each fix and stop once the page prints.

## Check the print account

1. Confirm whether the print service expects a short ID such as `jsmith` or a full email address such as `jsmith@example.com`.
2. Click the circular retry arrow beside the held job. If prompted, have the user enter their print username and current network password. Their Mac login password may be different.
3. If the prompt returns, [check the saved password](#clear-a-saved-printer-password). After a network password change, macOS may still be sending the old password.

### Clear a saved printer password

1. Press **Command + Space**, search for **Keychain Access**, and open it.
2. Select the **login** keychain. Search for the queue name or print server name.
3. Check the account and server on each match. Delete only password entries that clearly belong to this user and queue, including confirmed duplicates. Leave uncertain matches alone.
4. Cancel the stalled job with the user’s permission. Send a [one-page test](#verify-the-result) and have the user enter their current credentials when prompted.

## Reinstall the shared printer

Use this step if the queue is missing, the driver is incorrect, or the same account works on another Mac with the same queue. If IT manages the queue automatically, use the self-service app or contact IT.

1. Record the queue name and locate the approved macOS installer or setup instructions.
2. In **System Settings → Printers & Scanners**, Control-click the affected printer, choose **Remove Printer**, and confirm. Skip removal if the printer is missing.
3. Run the approved installer. For manual setup, click **Add Printer, Scanner, or Fax**, select the shared queue, choose the recommended driver, and click **Add**.
4. Confirm the intended queue appears in **Printers & Scanners**.

## Verify the result

**If the job already left the Mac**, check the printer display for errors. For secure printing, have the user sign in at the printer and release the job under their account. Check for the original job before sending another copy.

**If you need a test page**, open **Print Center**, select the printer, and choose **Printer → Print Test Page**. If that option is unavailable, open **TextEdit**, type `Printer test`, press **Command + P**, select the shared printer, and print one copy.

- [ ] **On the Mac**, the job appears and leaves the queue without errors or repeated password prompts.
- [ ] **At the printer**, the expected page prints successfully, immediately or after release.

## If printing still fails

Record the macOS version, queue name, exact error, test time, and steps already tried in a private support ticket. Note whether other users are affected and whether the job reached the release list. Leave passwords and document contents out of the ticket.

## References

- [Apple Support — Add and manage printers on Mac](https://support.apple.com/guide/mac-help/add-and-manage-printers-mh14004/mac)
- [Apple Support — Manage printers and print jobs with Print Center](https://support.apple.com/en-afri/guide/mac-help/mchl33bd189d/mac)
- [PaperCut — Hold for Authentication in a Mac print queue](https://www.papercut.com/kb/Main/HoldforAuthentication/)

---

Written by **Jerry R. Jones Jr.**
