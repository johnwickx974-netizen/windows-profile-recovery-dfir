# Windows User Profile Recovery — Incident Analysis Case Study

**Incident date:** 26 December 2026  
**Author:** Yogesh Malviya | B.Tech CSE student  
**Category:** Windows endpoint troubleshooting, digital forensics and incident response (DFIR)-related recovery  
**Outcome:** Original Windows profile restored; storage failure risk remains  
**Environment:** Personal Windows 10 PC (authorized system)

## 1. Executive summary

Following an unexpected power loss, Windows loaded a temporary user profile. Personal desktop customization, Rainmeter configuration, and settings appeared to be missing. The original user directory still existed, but the User Profile Service encountered a cyclic redundancy check (CRC) error while reading its `NTUSER.DAT` registry hive.

The investigation combined Windows event logs, registry analysis, disk-health checks, file recovery, and controlled remediation. A registry-only repair was unsuccessful. The original profile was ultimately restored after recovering the affected hive using DMDE, validating and rebuilding it with Windows registry utilities, preserving existing hive artifacts, and correcting the profile's registry mapping.

This was a real recovery incident on my own computer, not a simulated attack. I executed the troubleshooting and recovery steps with AI-assisted command guidance.

## 2. Initial observations

- A sudden power loss preceded the incident.
- Windows restarted into `C:\Users\TEMP`.
- The original profile directory and its `NTUSER.DAT` file still existed.
- The expected desktop wallpaper, Rainmeter customization, and personal settings were no longer loaded.
- Restarting again did not resolve the problem.

**Initial objective:** Restore the original profile while minimizing the risk of further data loss.

![Windows sign-in failure](evidence/01-sign-in-failure.webp)

*Evidence 1: Windows warned that the account could not be loaded.*

## 3. Tools and artifacts

| Tool or artifact | Purpose |
| --- | --- |
| Windows Event Viewer | Identify User Profile Service failures and error details |
| PowerShell | Inspect the system, test USB writes, and perform controlled recovery |
| Windows Registry / `reg.exe` | Inspect profile mappings and validate the recovered registry hive |
| SMART diagnostics | Assess physical HDD health |
| CHKDSK | Check filesystem health and reported bad sectors |
| SystemRescue | Attempt offline recovery; boot attempt unsuccessful |
| DMDE | Recover the unreadable user registry hive |
| SHA-256 | Verify the integrity of a USB test file after writing and reading |

## 4. Evidence and findings

| Observation | Interpretation |
| --- | --- |
| User Profile Service events 1508, 1509, 1502, 1511 and 1515 | Consistent with profile loading failures and a temporary-profile fallback |
| Event 1508 reported a CRC error against the original user's `NTUSER.DAT` | The user registry hive could not be reliably read |
| Original profile directory remained present | The symptoms were not evidence that all user files had been deleted |
| Seagate ST3500414CS 500 GB HDD: SMART status Caution | The source storage was unreliable |
| SMART C5 = 2; C6 = 2; BB = 371; C7 = 0 | Reported pending and uncorrectable sectors and other disk errors; values recorded during triage |
| CHKDSK reported 4 KB in bad sectors despite intact filesystem structure | A filesystem check did not establish that the drive was healthy |
| Registry-only repair did not restore the profile | Correcting the account mapping alone was insufficient |

### Working diagnosis

The immediate profile-loading failure was associated with an unreadable user registry hive. Physical disk read problems were strongly supported by the CRC error, SMART observations, and bad-sector report. The power loss preceded the failure, but the investigation did not establish that it caused the disk deterioration or identify the exact physical failure mechanism.

No malicious activity was established. This was not investigated as a confirmed security breach.

## 5. Recovery process

| Phase | Action | Result |
| --- | --- | --- |
| Triage | Compared temporary and original profile paths, reviewed event logs | Identified the hive-read failure |
| Storage assessment | Reviewed SMART attributes and CHKDSK output | Identified a failing-storage risk |
| Initial repair | Attempted to restore the original SID mapping from its `.bak` entry and reset profile state | Unsuccessful; hive problem remained |
| Preservation | Copied critical project files and available registry logs to external storage; direct copy of the original hive failed or was unavailable | Partial backup obtained |
| Offline recovery attempt | Tried SystemRescue through a bootable USB | Unsuccessful boot; switched approach |
| Recovery media validation | Performed an 8 MB write/read test on an exFAT USB drive using SHA-256 | Hash comparison matched |
| File recovery | Recovered the original `NTUSER.DAT` with DMDE to the USB drive | Recovered hive size: 5,242,880 bytes (5 MiB) |
| Hive validation | Used `reg load`, `reg save`, and `reg unload` on the recovered hive | Hive was loadable; a rebuilt copy was produced |
| Controlled restoration | Preserved 10 original `NTUSER.DAT*` artifacts, installed the rebuilt hive, restored the SID mapping, reset `State` to 0, and checked permissions | Recovery completed |
| Verification | Signed back into the original profile | Original desktop customization returned |

Partitions E: and F: were on the same failing physical disk and were not independent backups.

![USB filesystem error](evidence/02-usb-filesystem-error.webp)

*Evidence 2: The USB destination was initially inaccessible; this was a separate obstacle in the recovery workflow.*

![Recovered user hive](evidence/03-recovered-hive.webp)

*Evidence 3: The recovered 5,120 KB NTUSER.DAT was visible on the USB drive in the DMDE folder.*

![Registry hive test files](evidence/04-hive-test-files.webp)

*Evidence 4: USB HiveTest folder containing NTUSER.DAT and two transaction logs; this image shows the files present, not the results of registry validation.*

## 6. Technical explanation

Windows stores per-user registry settings in `NTUSER.DAT`. During sign-in, Windows needs to load the profile and its associated user registry hive. The observed CRC error prevented normal loading; correcting only the profile mapping did not repair the unreadable hive.

The registry mapping investigated was:

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList\<REDACTED-SID>
```

The successful workflow combined two separate repairs:

1. Recover and validate the user registry hive.
2. Reconnect the original profile mapping and reset its state.

```mermaid
flowchart TD
    A[Unexpected power loss] --> B[Windows loads temporary profile]
    B --> C[Inspect Event Viewer and ProfileList]
    C --> D[CRC error on NTUSER.DAT]
    D --> E[SMART and CHKDSK show disk concerns]
    E --> F[Initial registry repair fails]
    F --> G[Preserve accessible data]
    G --> H[Recover hive using DMDE]
    H --> I[Validate and rebuild hive with reg.exe]
    I --> J[Preserve original hive artifacts]
    J --> K[Restore hive and profile mapping]
    K --> L[Verify sign-in to original profile]
    L --> M[Profile restored; disk risk remains]
```

The following are illustrative validation command forms, not the full historical remediation script. Paths and mount names are sanitized:

```powershell
reg.exe load HKU\RecoveryHive "<recovered-hive-path>"
reg.exe save HKU\RecoveryHive "<rebuilt-hive-path>"
reg.exe unload HKU\RecoveryHive
```

**Safety:** This example is documentation, not a universal repair procedure. Do not modify a live profile hive or registry mapping without verified backups, authorization, and a recovery plan.

## 7. Outcome and verification

- The original Windows profile became accessible again.
- The previous Batman wallpaper returned, providing a visible indication of restored user settings.
- Recovery artifacts and the recovery account were retained at the time of successful sign-in.
- The HDD still showed pending and uncorrectable sectors.
- Restoring the profile did not repair the failing HDD or prove that every user setting and file had been recovered.

Recommended follow-up: maintain a separate verified backup and replace the unreliable drive. Avoid unnecessary writes or intensive diagnostics until essential data is backed up.

![Restored Windows desktop](evidence/05-restored-desktop.webp)

*Evidence 5: A photograph of the original customized desktop after successful sign-in.*

## 8. Lessons learned

- A temporary profile does not necessarily mean the original user data has been deleted.
- Event logs can reveal the immediate failure mechanism before remediation begins.
- Registry repair and hive recovery address different problems.
- Multiple partitions on one failing drive do not provide independent backup redundancy.
- A valid hash comparison for a test file verifies that specific transfer, not the integrity of every recovered artifact.
- A successful sign-in is a recovery milestone, not proof of disk health.
- Unsuccessful troubleshooting attempts are worth documenting.

## 9. Forensic limitations and evidence status

This report was reconstructed from the incident's troubleshooting conversation after recovery. Event IDs, disk diagnostics, and actions are recorded from that discussion. Five original uploaded photographs and screenshots are included. Original event-log exports, SMART screenshots, hash digests, raw hive copies, and a full timestamped command log are not attached. The SMART and ProfileList screenshots were located and inspected but intentionally omitted because they display device identifiers and the full SID. The report records their relevant findings in text.

A forensic disk image and complete chain of custody were not established. Registry changes were made during live recovery, so this exercise should be described as DFIR-related incident investigation and remediation, not an evidence-preserving forensic examination. Exact user identifiers and personal paths have been redacted. No unsupported claims about attacker activity, data exfiltration, or eradication are made.

## 10. Skills demonstrated and next steps

- Windows endpoint triage and event-log interpretation
- Registry structure and user-profile architecture
- Storage-health evidence interpretation
- Data recovery and hive validation
- Basic integrity testing with SHA-256
- Recovery verification and transparent technical documentation

**Learning note:** The commands were provided with AI assistance and executed by me on my own machine. My next goal is to reproduce the diagnostic steps in a disposable Windows lab and explain each command independently.

---

*Portfolio case study — authorized personal endpoint recovery.*
