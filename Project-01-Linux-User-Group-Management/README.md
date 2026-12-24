# Project 01: Linux User and Group Management

## 1. Project Overview

This project demonstrates practical Linux user and group administration using CentOS Linux. It covers creating and managing user accounts, configuring department groups, assigning users to groups, managing passwords, controlling account access, and verifying user configurations.

The project simulates a real-world organizational environment with different departments and administrative users.

## 2. Objectives

- Create and manage Linux user accounts.
- Create and manage department-based groups.
- Assign users to supplementary groups.
- Configure and manage user passwords.
- Lock and unlock user accounts.
- Check password and account status.
- Delete user accounts.
- Verify user and group configurations.
- Understand administrative privileges using sudo.

## 3. Environment

- Operating System: CentOS Linux
- Virtualization Platform: VMware Workstation
- Shell: Bash
- Administrative Access: Root
- User Management Tools: useradd, usermod, userdel
- Group Management Tools: groupadd, groupmod, groupdel

## 4. Users and Groups Created

Created the following department groups and user accounts:

- HR
  - rahul
  - priya

- Developers
  - arun
  - rohit

- Finance
  - amit
  - sneha

- Testing
  - testuser1
  - testuser2

- Administrative group
  - admin1
  - testadmin

## 5. Commands Used

### A. Administrative Access

```bash
sudo -i
```

Switch to the root user for administrative tasks.

### B. Group Creation

```bash
groupadd hr
groupadd developers
groupadd finance
groupadd testing
```

Create department-based groups.

### C. User Creation

```bash
useradd rahul
useradd priya
useradd arun
useradd rohit
useradd amit
useradd sneha
useradd testuser1
useradd testuser2
```

Create Linux user accounts.

### D. Password Configuration

```bash
passwd rahul
passwd priya
passwd arun
passwd rohit
```

Configure passwords for user accounts.

### E. Supplementary Group Assignment

```bash
usermod -aG hr rahul
usermod -aG hr priya

usermod -aG developers arun
usermod -aG developers rohit

usermod -aG finance amit
usermod -aG finance sneha

usermod -aG testing testuser1
usermod -aG testing testuser2
```

Assign users to their respective department groups.

### F. Account Locking and Unlocking

```bash
usermod -L rahul
usermod -U rahul
```

Lock and unlock a user account.

### G. Password Status Verification

```bash
passwd -S rahul
```

Check the password status of a user.

### H. User Deletion

```bash
userdel -r rohit
```

Delete a user account and its home directory.

### I. User Verification

```bash
id rahul
id priya
id arun
id amit
```

Display user IDs and group memberships.

### J. Group Verification

```bash
getent group hr
getent group developers
getent group finance
getent group testing
```

Verify group information and membership.

## 6. User Account Management

- Created multiple Linux user accounts.
- Configured user passwords.
- Modified user account properties.
- Practiced account locking and unlocking.
- Deleted a user account.

## 7. Group Management

- Created department-based groups.
- Assigned users to supplementary groups.
- Verified group memberships.

## 8. Account Security

- Practiced user account locking and unlocking.
- Checked password status.
- Explored administrative access using root privileges.

## 9. Verification

Used the following commands to verify configurations:

```bash
id username
groups username
getent passwd
getent group
passwd -S username
```

## 10. Screenshots

Added terminal screenshots demonstrating:

- Department group creation.
- User account creation.
- Password configuration.
- Supplementary group assignment.
- Account locking and unlocking.
- Password status verification.
- User deletion.
- Final user and group verification.

## 11. Project Outcome

Successfully gained practical experience in Linux user and group administration using CentOS. Learned to create and manage user accounts, configure department groups, assign group memberships, manage passwords, control account access, and verify user configurations.
