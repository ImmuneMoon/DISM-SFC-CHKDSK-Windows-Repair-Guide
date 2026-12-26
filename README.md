# DISM, SFC, and CHKDSK Windows Repair Guide

![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white)
![Tools: DISM, SFC, CHKDSK](https://img.shields.io/badge/Tools-DISM%20%7C%20SFC%20%7C%20CHKDSK-5c2d91)
![Requires administrator](https://img.shields.io/badge/Requires-Administrator-d73a49)
[![Last updated](https://img.shields.io/github/last-commit/ImmuneMoon/DISM-SFC-CHKDSK-Windows-Repair-Guide?label=updated)](https://github.com/ImmuneMoon/DISM-SFC-CHKDSK-Windows-Repair-Guide/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 [Download the PDF](DISM-SFC-CHKDSK-Windows-Repair-Guide.pdf)**

A simple guide to check for, &amp; repair corrupted, or missing Windows files
-
*Brief Overview*
* To use chkdsk, dism, and sfc together, run them in this order:

  - First, use **DISM /Online /Cleanup-Image /RestoreHealth** to repair the Windows image 
  
  - Second, run **sfc /scannow** to fix system files

  - Third, use **chkdsk [DRIVE LETTER] /f /r** to check and repair the hard drive.

This sequence ensures that the system file source (dism) is repaired before sfc 
attempts to fix system files, and chkdsk addresses potential disk corruption after 
the file system has been checked. 
-
***Step By Step***
-
1. Open Command Prompt, or Powershell with admin privileges by clicking the Start button,
then type cmd, or powershell, and right-click on the "Command Prompt", or "Powershell" search result.

2. Select "Run as administrator" from the context menu.

3. Then confirm the User Account Control prompt by clicking "Yes" to launch the Command Prompt,
  or Powershell with elevated privileges. Once the window opens, take note of your drive letter for later.
   Usually Windows is installed on the *C:* Drive.

   You'll know it worked because the window's title bar starts with **Administrator:**. If it doesn't, close the window and do steps 1 to 3 again.
   To check your drive letter, open File Explorer, click **This PC** in the left pane, and look under **Devices and drives**: the drive with the Windows logo on its icon (usually **Local Disk (C:)**) is the one Windows is on.

4. From your chosen window, first type, or paste (Ctrl+V), into the window:
  **DISM /Online /Cleanup-Image /RestoreHealth**
   Then press *Enter* and wait for the process to complete.

   <img width="1096" height="632" alt="image" src="https://github.com/user-attachments/assets/b3b4091f-8aa0-4e36-ae30-adca8732314e" />

   *This process can take some time*. The system will scan the Windows image for corrupted files and then download 
   and replace the corrupted files from Windows Update if any are found.
   If the process fails, run it from *Safe Mode*.

   What the parts mean: `/Online` works on the Windows you're running right now, `/Cleanup-Image` works on Windows' own store of system files (the "image"), and `/RestoreHealth` scans that store and repairs it, downloading good copies from Windows Update. The PC needs to be online.
   * **Went well:** a progress bar in square brackets climbs to 100%. It can sit on one percentage for many minutes; that's normal. It ends with `The restore operation completed successfully.` and `The operation completed successfully.`
   * **If you see** `Error: 740` and `Elevated permissions are required to run DISM.`, the window isn't an administrator window. Close it and start again from step 1.
   * **If you see** `Error: 0x800f081f` and `The source files could not be found.`, DISM couldn't get good copies. Check the PC is connected to the internet and run it again. If it fails again, the in-place repair install in [Fix Stuck Windows Update Prompts](https://github.com/ImmuneMoon/Fix-Stuck-Windows-Update-Prompts#phase-6-an-update-that-keeps-failing-prompt-f) (step 9) repairs the same files.
   * **The window:** keep it open until you see the prompt again. Closing it stops the repair.

   To start in *Safe Mode*: open **Settings** (click the Start button, type `settings`, press *Enter*). On Windows 11 click **System** > **Recovery**; on Windows 10 click **Update & Security** > **Recovery**. Next to (or under) **Advanced startup**, click **Restart now**. After the restart, choose **Troubleshoot** > **Advanced options** > **Startup Settings** > **Restart**, then press *5* for **Safe Mode with Networking** (DISM needs the internet) or *4* for plain **Safe Mode**. If the PC asks for a BitLocker recovery key, see the BitLocker note in [Fix Stuck Windows Update Prompts](https://github.com/ImmuneMoon/Fix-Stuck-Windows-Update-Prompts#if-windows-wont-start-afterward). To leave Safe Mode, just restart normally.

5. From your same chosen window, then type, or paste (Ctrl+V), into the window:
  **sfc /scannow**
   Then press *Enter* and wait for the process to complete.

   *This process can take some time*. The process will check the integrity of your system files and repair any it finds corrupted or missing. 

   `sfc` is the System File Checker, and `/scannow` tells it to check every protected Windows file now and replace damaged ones from the store DISM just repaired.
   * **Went well:** it counts up to `Verification 100% complete.` and then says either `Windows Resource Protection did not find any integrity violations.` (nothing was wrong) or `Windows Resource Protection found corrupt files and successfully repaired them.` (it fixed them).
   * **If you see** `Windows Resource Protection found corrupt files but was unable to fix some of them.`, restart the PC, run step 4 (DISM) again, then run `sfc /scannow` again. The details are in the file `C:\Windows\Logs\CBS\CBS.log`.
   * **If you see** `Windows Resource Protection could not perform the requested operation.`, run it again from *Safe Mode* (see step 4).
   * **If you see** `You must be an administrator running a console session in order to use the sfc utility.`, the window isn't an administrator window. Close it and start again from step 1.
   * **The window:** keep it open until it reaches 100% and shows one of those messages. Closing it stops the scan.

6. Finally, type the following command and press *Enter* to schedule a scan that will run on the next reboot:
  **chkdsk [DRIVE LETTER] /f /r**
   This is where the drive letter you noted earlier is needed, for example, your command may look like
   **chkdsk C: /f /r**
   if Windows is on your *C:* drive.
   The */f* parameter fixes file system errors, and the */r* parameter finds and repairs bad sectors.
   Since we are checking the system drive in this case, you will be prompted to schedule the check for the next system restart. 
  When prompted, type *Y* and press *Enter*.

   `chkdsk` is Check Disk. It can't check the drive Windows is running from while Windows is using it, so it asks one question:
   `Chkdsk cannot run because the volume is in use by another process.  Would you like to schedule this volume to be checked the next time the system restarts? (Y/N)`
   * *Y* schedules the check for the next restart. *N* cancels it, and nothing is checked.
   * **Went well:** after *Y*, it says `This volume will be checked the next time the system restarts.`
   * **If you see** a message starting `Access Denied as you do not have sufficient privileges`, the window isn't an administrator window. Close it and start again from step 1.
   * **If you see** a message that the drive can't be found or the parameter is incorrect, check the drive letter and the colon after it (`C:`), and the spaces between the parts.
   * **The window:** once it says the volume will be checked, you can close it.

7. Restart your computer once the processes are finished, and you've scheduled *chkdsk*, for the changes to take effect.
  *chkdsk* will run after your system has restarted.

   To restart, click the Start button, then the **Power** button, then **Restart**. Before Windows loads, a black screen shows the drive being scanned and repaired with a percentage (unsure of the exact wording). With */r* this can take an hour or more on a large or slow drive. Don't turn the PC off; let it finish and Windows will start by itself.
   To read what *chkdsk* found afterwards: click the Start button, type `eventvwr`, and press *Enter* to open Event Viewer. In the left pane open **Windows Logs** > **Application**. In the right pane click **Filter Current Log...**, choose **Wininit** in the **Event sources** list, and click **OK** (unsure). Double-click the entry to read the report.

Windows Update still failing after these repairs? See [Fix Stuck Windows Update Prompts](https://github.com/ImmuneMoon/Fix-Stuck-Windows-Update-Prompts#phase-6-an-update-that-keeps-failing-prompt-f) for the Windows Update reset steps and an in-place repair install that keeps your files and apps.

Just moved Windows to a new PC? Run these repairs if anything acts up, and see [Move Windows to a New PC](https://github.com/ImmuneMoon/Move-Windows-to-a-New-PC#9-after-the-move) for the rest of the after-move checklist.

Learning IT support? These repairs are good hands-on practice for CompTIA A+. See my [IT Support Careers and Certifications guide](https://github.com/ImmuneMoon/IT-Support-Careers-and-Certifications#112-practice-with-this-sites-guides).

## ☕ Support the Project

If you find this project helpful and want to support further development by Fulllion Creative Works, consider leaving a tip!

* [Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=LCDZX75HR4CLC)
* [Support on Ko-fi](https://ko-fi.com/fulllion)

---
© 2026 Fulllion Creative Works. All rights reserved.

