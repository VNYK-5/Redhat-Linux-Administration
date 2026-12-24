# Project 2: File Permissions and ACL Configuration

## 1. Project Overview

**Scenario:** TechSolutions Pvt. Ltd. needs separate directory access for HR, Developers, and Finance departments.

**Objective:** Configure Linux users, groups, file permissions, SGID, Sticky Bit, and Access Control Lists (ACL).

## 2. Environment

- OS: CentOS Linux
- Platform: VMware
- User: Root

## 3. Create Department Groups

```bash
groupadd hr
```

```bash
groupadd developers
```

```bash
groupadd finance
```

## 4. Create Users

```bash
useradd -m john
```

```bash
useradd -m david
```

```bash
useradd -m mike
```

## 5. Assign Users to Groups

```bash
usermod -aG hr john
```

```bash
usermod -aG developers david
```

```bash
usermod -aG finance mike
```

## 6. Create Department Directories

```bash
mkdir -p /company/hr
```

```bash
mkdir -p /company/developers
```

```bash
mkdir -p /company/finance
```

## 7. Configure Group Ownership

```bash
chgrp hr /company/hr
```

```bash
chgrp developers /company/developers
```

```bash
chgrp finance /company/finance
```

## 8. Configure Directory Permissions

```bash
chmod 755 /company
```

```bash
chmod 770 /company/hr
```

```bash
chmod 770 /company/developers
```

```bash
chmod 770 /company/finance
```

## 9. Configure SGID

```bash
chmod g+s /company/hr
```

```bash
chmod g+s /company/developers
```

```bash
chmod g+s /company/finance
```

SGID ensures that new files and directories inherit the department directory's group ownership.

## 10. Configure Shared Directory and Sticky Bit

```bash
mkdir -p /company/shared
```

```bash
chmod 1777 /company/shared
```

Sticky Bit prevents ordinary users from deleting or renaming files owned by other users in the shared directory.

## 11. Configure ACL

```bash
setfacl -m u:john:rwx /company/developers
```

View ACL permissions:

```bash
getfacl /company/developers
```

This grants John additional access to the Developers directory without adding him to the Developers group.

## 12. Verify Configuration

```bash
id john
```

```bash
id david
```

```bash
id mike
```

```bash
ls -ld /company/hr
```

```bash
ls -ld /company/developers
```

```bash
ls -ld /company/finance
```

```bash
ls -ld /company/shared
```

```bash
getfacl /company/developers
```

## 13. Skills Learned

- Linux user and group management
- Group ownership using chgrp
- File and directory permissions using chmod
- SGID configuration
- Sticky Bit configuration
- ACL management using setfacl and getfacl
- Permission verification

## 14. Conclusion

Successfully configured department-based access control and shared directory permissions using Linux file permissions, SGID, Sticky Bit, and ACL.
