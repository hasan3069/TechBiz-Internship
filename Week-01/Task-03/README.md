# Week 01 — Task 03: Windows Fundamentals 1

**Platform:** TryHackMe  
**Room:** [Windows Fundamentals 1](https://tryhackme.com/room/windowsfundamentals1xbx)  
**Status:** Completed

## Overview

This room introduces the Windows operating system and its everyday administrative features. It explores the Windows desktop, file system, important system folders, local user accounts, permissions, User Account Control (UAC), Settings, Control Panel, and Task Manager.

These concepts are useful for system administration and cybersecurity. Understanding how Windows stores files, controls access, and runs processes helps an analyst investigate suspicious activity and recognize potentially unsafe system changes.

## 1. Windows Editions

Windows has evolved through several releases, including Windows XP, Vista, 7, 8, 10, and 11. Different editions are designed for different environments and provide different features.

The room compares Windows Home and Pro editions and introduces Windows Server. A notable difference discussed is that Pro supports BitLocker drive encryption, which is not available in the same way in the Home edition. Windows Server editions are designed for server and organizational workloads.

**Security relevance:** The Windows edition matters because available security, management, and encryption features can differ. When assessing a computer, identify its edition and version rather than assuming every Windows system has the same capabilities.

## 2. Introduction to Windows

Windows is an operating system made up of system files, utilities, settings, and features. It provides the interface through which users interact with hardware and applications.

The TryHackMe exercise uses a Windows Server 2019 Standard lab machine. The room asks learners to start the virtual machine and become familiar with the environment before exploring its components.

**Security relevance:** Knowing the operating system and environment is a basic first step in system administration and security assessment.

## 3. The Desktop and Graphical User Interface (GUI)

The desktop is the main workspace shown after a user signs in. The room introduces these common GUI components:

- **Desktop:** Displays shortcuts to applications, folders, and files.
- **Start Menu:** Provides access to installed applications, tools, settings, and power options.
- **Search box:** Helps locate applications, files, folders, and settings.
- **Task View:** Helps view and switch between open windows and virtual desktops.
- **Taskbar:** Shows open or pinned applications and provides quick access to tools.
- **Toolbars:** Can provide additional shortcuts and controls.
- **Notification Area:** Commonly displays the clock, network, volume, and other status icons.

The desktop can be customized. Right-clicking the desktop opens a context menu for actions such as arranging icons or creating shortcuts. Display settings control screen resolution and orientation, while Personalize provides options such as wallpaper, themes, fonts, and colours.

The Start Menu gives access to applications and account actions. Applications can be pinned to Start, and the taskbar can be customized to show or hide certain elements.

**Security relevance:** Familiarity with the GUI helps an analyst navigate a Windows host, locate system tools, and inspect settings during an investigation.

## 4. The Windows File System — NTFS

Modern Windows installations commonly use **NTFS (New Technology File System)**. The room contrasts NTFS with older file systems such as FAT16/FAT32 and HPFS.

NTFS provides several useful capabilities:

- Supports files larger than 4 GB.
- Supports permissions on files and folders.
- Supports file and folder compression.
- Supports encryption through Encrypting File System (EFS).
- Uses journaling to help recover file-system consistency after certain failures.

### NTFS permissions

Permissions determine what a user or group can do with a file or folder. The room introduces these permission levels:

| Permission | General purpose |
|---|---|
| Full control | Allows broad control, including changing permissions |
| Modify | Allows modifying and deleting items |
| Read & Execute | Allows viewing and running applicable files |
| List folder contents | Allows listing items in a folder |
| Read | Allows viewing file or folder information |
| Write | Allows creating or changing items |

To inspect permissions, right-click a file or folder, select Properties, open the Security tab, and select a user or group. The displayed permissions show the access granted or denied to that identity.

### Alternate Data Streams (ADS)

NTFS supports Alternate Data Streams. A file can contain its normal data stream and additional named streams. Windows File Explorer does not normally display these additional streams in its standard view.

ADS has legitimate uses, such as storing information associated with downloaded files, but it can also be abused to hide data. This makes awareness of ADS relevant to forensic analysis and threat hunting.

**Security relevance:** File permissions help protect sensitive data from unauthorized access. Hidden or unexpected alternate streams may also deserve investigation when examining a suspicious file.

## 5. Windows and System32 Folders

The Windows directory is traditionally located at C:\Windows, although its location can vary. Windows provides the %windir% environment variable to refer to the Windows directory without assuming a fixed drive or path.

The System32 directory contains important Windows operating-system files and many built-in utilities. The room warns that deleting or modifying files in this directory carelessly can make the operating system unusable.

**Security relevance:** System directories are critical areas of a Windows host. Analysts should understand their purpose and avoid making unverified changes to them.

## 6. User Accounts, Profiles, and Permissions

A typical local Windows system has two common account types:

- **Administrator:** Can perform system-level tasks such as managing users and groups, changing system settings, and installing software.
- **Standard User:** Intended for everyday work and generally has fewer privileges. It can manage its own files and settings but cannot freely make system-wide changes.

Each user receives a profile when they first sign in. User profile folders are normally stored under C:\Users and commonly contain Desktop, Documents, Downloads, Music, and Pictures folders.

The room also introduces Local Users and Groups management. Running lusrmgr.msc opens the management console, where an administrator can inspect local user accounts and groups. Users assigned to a group inherit the permissions associated with that group, and one user can belong to multiple groups.

**Security relevance:** Applying least privilege reduces the impact of mistakes and malware. Everyday accounts should not have more permissions than their tasks require.

## 7. User Account Control (UAC)

**User Account Control (UAC)** helps prevent unauthorized system changes by prompting for approval or administrator credentials when an operation requires elevated privileges.

An administrator account does not need to run every application with elevated permissions. When an action requires higher privileges, Windows can display a UAC prompt so the user can approve or deny the request.

The room demonstrates this using a standard user attempting to install a program. The shield icon indicates that the action may require elevation. Without the required approval or credentials, the installation does not proceed.

**Security relevance:** UAC adds a layer of protection against unwanted changes. Users should carefully review elevation prompts, especially when they appear unexpectedly.

## 8. Settings and Control Panel

Windows provides two main interfaces for changing system configuration:

- **Settings:** The modern interface for common system, device, network, personalization, and application settings.
- **Control Panel:** The older management interface that still provides access to various configuration tools and advanced options.

Some settings can lead from the Settings application to a Control Panel window. For example, network adapter options may open through the Control Panel.

The Control Panel's Programs and Features section can be used to review installed applications, including details such as application names, publishers, and versions. Its view can also be changed to display settings using different layouts.

**Security relevance:** Reviewing installed applications can help identify unfamiliar software. Knowing where configuration options are located also helps when checking a system's security posture.

## 9. Task Manager

Task Manager provides information about applications and processes currently running on Windows. It also helps monitor system resource usage, including CPU and memory.

The room demonstrates opening Task Manager from the taskbar and switching from the simplified view to More details for a fuller view.

Task Manager is useful for checking running applications and investigating unusual resource usage. It is an initial inspection tool; process names and resource usage alone do not prove that a process is malicious.

**Security relevance:** Task Manager gives a quick overview of system activity and can help identify processes that need further investigation.

## 10. Key Learning Outcomes

After completing this room, I learned to:

1. Recognize the purpose of different Windows editions.
2. Navigate the Windows desktop, Start Menu, taskbar, and notification area.
3. Understand the purpose and capabilities of NTFS.
4. Inspect file and folder permissions through the Security tab.
5. Understand Alternate Data Streams and why hidden streams can matter in forensics.
6. Identify the Windows directory, %windir%, and the purpose of System32.
7. Differentiate Administrator and Standard User accounts.
8. Understand user profiles, local groups, and inherited group permissions.
9. Explain how UAC helps control privileged actions.
10. Locate common configuration options through Settings and Control Panel.
11. Use Task Manager to review running applications, processes, and resource usage.

## Conclusion

Windows Fundamentals 1 provided a foundation for understanding how a Windows computer is organized and managed. The most important cybersecurity lessons are to understand account privileges, apply least privilege, review file permissions, treat system directories carefully, and pay attention to UAC prompts and running processes.

These fundamentals support later learning in Windows administration, digital forensics, incident response, and security monitoring.

## Reference

- TryHackMe — [Windows Fundamentals 1](https://tryhackme.com/room/windowsfundamentals1xbx)

*Note: This write-up documents the room's learning topics. Lab-specific answers, flags, and machine-specific values are not included because they depend on the learner's individual lab session.*
