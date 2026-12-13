# Benjamin Chukwu

I provide **IT support** in Lagos, Nigeria. I troubleshoot Windows and Linux computers, help people recover files and get devices back on their networks. I hold **CompTIA A+** and **CompTIA Security+**.

My next step is systems administration and infrastructure. I practise networking and diagnostic automation in personal labs, with a longer-term interest in DevOps. I use this profile to document what failed, how I narrowed it down and how I checked the fix.

## Selected troubleshooting work

| Case | What I did | How I checked it |
| --- | --- | --- |
| [Ventoy storage recovery](https://github.com/BenjaminChukwu05/fix_disk_utility) | Fedora and Windows disagreed about an exFAT volume. I backed up 157,342 files (about 321 GB), checked the copy and repaired the filesystem metadata. | Compared the original files by checksum after repair, then tested UEFI boot and ISO launch. |
| [Fedora boot recovery](https://github.com/BenjaminChukwu05/fedora-grub-luks-offline-upgrade-guide) | Traced a GRUB prompt after an upgrade to the boot sequence for an encrypted partition and corrected the EFI configuration. | Confirmed a normal reboot. I tested the update hook during an online transaction. A fresh offline upgrade remains untested. |
| [Fedora TLS troubleshooting](https://github.com/BenjaminChukwu05/fedora-iloader-tls-fix) | Isolated an iLoader certificate-chain failure after checking DNS and TCP connectivity. I scripted an application-specific CA bundle and launcher. | Tested certificate verification with the system trust store unchanged. |

More [technical incident reports](https://github.com/BenjaminChukwu05/technical-incident-reports) cover device recovery, backups and dual-boot troubleshooting. I record unresolved issues alongside the checks that passed.

## Diagnostics and infrastructure

**Systems Administration Toolkit** · I developed read-only Bash and PowerShell scripts to collect network, storage, service, firewall and virtualization diagnostics on Linux, Windows and KVM/libvirt hosts. I keep evidence collection separate from changes to the machine.

**Windows endpoint support** · I provisioned a Windows 11 thin client using a reviewed PowerShell profile, checked the optional app cleanup and resolved a missing framework dependency that prevented WinGet from running.

**Windows and Linux lab** · I build and run virtual machines with KVM/QEMU and libvirt and practise Windows Server, Active Directory and Group Policy. When file transfers worked in only one direction between a Fedora host and a Windows guest, I traced the issue to the host firewall, tested a narrow change and verified transfers in both directions.

**AWS deployment** · In a personal project, I deployed PrestaShop on Ubuntu EC2 with a separate RDS MySQL database. I traced a failed installation to memory exhaustion, configured persistent swap and verified that installation completed.

## Automation and learning

- [Study Engine Anki Toolkit](https://github.com/BenjaminChukwu05/study_engine_anki_toolkit) · Python validators, tested card templates and synthetic tests for checking study data before import.
- [ProPresenter Service Scheduler](https://github.com/BenjaminChukwu05/propresenter-service-scheduler) · An early Python prototype that reads a CSV schedule and uses the ProPresenter API for countdowns and stage messages. It includes a dry run to preview the schedule.
- [Home network discovery](https://github.com/BenjaminChukwu05/Network_Discovery_Using_Nmap) · An earlier Nmap learning log with a correction explaining what the original evidence could establish.

## Experience

**E-Channel Operations Officer (Internship) · Liquidcrest Microfinance Bank Limited**  
Digital Banking Division · October 2026 – Present  
I review payment exceptions, validate records and prepare Excel reports for escalation. I track POS terminal assignments and repairs, coordinate service requests and reconcile card deliveries against digital records.

**Freelance IT & Computer Support · Self-Employed**  
January 2024 – Present  
I help individuals and small clients with boot failures, hardware upgrades, operating system installation, file migration, recovery, peripherals and local network problems.

**AV & Technical Support Volunteer · RCCG GSP**  
September 2022 – Present  
I troubleshoot live presentation, broadcast and display systems, document workflows and have trained 10+ volunteers.

**Media & Presentation Operator (Contract) · Film Joints Awards**  
February – March 2026  
I coordinated ProPresenter cues, nominee reels and stage playback with the audio and stage teams.

**IT Support Intern / Computer Operator · Norris Business Center**  
May 2018 – December 2020  
I supported desktop software, drivers, printers, scanners and document processing.

## Education and credentials

**B.Sc. Industrial Mathematics and Computer Science** · University of Lagos (UNILAG) · Completed August 2026

| Certification | Exams | Issued | Valid through |
| --- | --- | --- | --- |
| [CompTIA A+ ce Certification](https://www.credly.com/badges/98418204-880c-44bb-af49-499ff585a372/public_url) | 220-1201 and 220-1202 | 11 December 2026 | 11 December 2029 |
| [CompTIA Security+ ce Certification](https://www.credly.com/badges/3536b06c-7cb3-4472-9ad3-078b8a0b264e/public_url) | SY0-701 | 9 April 2025 | 9 April 2028 |

**Training** · CompTIA Tech+ coursework, TryHackMe Pre Security (Legacy) in June 2025 and GOMYCODE’s Introduction to Cyber Security / Security+ 701 training diploma in September 2024.  
**Job simulation** · Mastercard Cybersecurity on Forage, October 2024.

[LinkedIn](https://www.linkedin.com/in/benjamin-chukwu-106a03281/) · [Credly](https://www.credly.com/users/benjamin-chukwu.8de3b77d) · [Hashnode](https://hashnode.com/@A-buka) · [A.buka Analyzes](https://abuka-analyzes.hashnode.dev/) · [TryHackMe](https://tryhackme.com/p/A.buka) · [X](https://x.com/Benjami39972425)
