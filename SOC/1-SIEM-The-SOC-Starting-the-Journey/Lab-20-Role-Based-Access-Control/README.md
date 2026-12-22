# Lab 20 — Role-Based Access Control (RBAC)

## 1. Problem and SOC scenario

A SOC contains analysts, engineers and administrators. If every user can modify sensitive data or configurations, an accidental or malicious change can affect the whole environment. Role-based access control limits users to the access needed for their duties.

## 2. Objectives

- Explain users, groups, roles and least privilege.
- Apply Linux permissions and POSIX ACLs.
- Interpret the ACL mask and effective permissions.
- Verify read-only and administrative access.

## 3. Core concepts

**Authentication** establishes who the user is. **Authorization** determines what the user can do. Linux mode bits define owner, group and other permissions. **POSIX ACLs** add named user/group permissions. The ACL **mask** limits the effective permissions of named users, named groups and the owning group entry.

## 4. Simple analogy

A role is an office access badge. An analyst badge may open the evidence room for reading, while an administrator badge permits controlled changes. The badge should not grant access to every room by default.

## 5. Lab access model

```text
root
 |
 +-- /var/restricted
       |
       +-- admin group: controlled write access
       |
       +-- analyst group: read / traverse only
       |
       +-- other: no access
```

## 6. Practical implementation

### Task 1 — Inspect the directory and ACL

```bash
sudo ls -ld /var/restricted
sudo getfacl /var/restricted
```

### Task 2 — Apply group permissions

Example directory baseline:

```bash
sudo chown root:admin /var/restricted
sudo chmod 750 /var/restricted
sudo setfacl -m g:analyst:r-x /var/restricted
sudo setfacl -m o::--- /var/restricted
```

The owner remains root. The directory's owning group is admin. The named ACL grants the analyst group read and execute (traverse) access but no write permission.

### Task 3 — Verify the mask and effective rights

```bash
sudo getfacl /var/restricted
```

The retained lab output showed:

```text
# owner: root
# group: admin
user::rwx
group::r-x
group:analyst:r-x
mask::r-x
other::---
```

The mask is `r-x`, so the named analyst ACL has effective `r-x`. If the mask were changed to `r--`, execute permission would no longer be effective for that named group even if its ACL entry still displayed `r-x`.

### Task 4 — Test as the intended roles

```bash
sudo -u analyst_user ls /var/restricted
sudo -u analyst_user touch /var/restricted/analyst-test.txt
sudo -u admin_user touch /var/restricted/admin-test.txt
```

Use users that are members of the expected groups and verify membership with `id <username>`. A write attempt by the analyst should fail when the ACL does not grant write.

## 7. Observed result and interpretation

The retained `getfacl` output confirmed root ownership, admin as the owning group, a named analyst ACL of `r-x`, a mask of `r-x` and no permissions for other. This is a concrete example of least-privilege directory access.

## 8. Verification

- Confirm user group membership with `id`.
- Confirm directory ownership and mode with `ls -ld`.
- Confirm ACL entries and mask with `getfacl`.
- Test read/traverse and write separately as each role.
- Use `getfacl -e` where available to inspect effective permissions.

## 9. Troubleshooting

- Permission denied for analyst read: check directory execute permission, parent directory traversal and group membership.
- Analyst can write unexpectedly: inspect named ACLs, owning group, mask and inherited/default ACLs.
- Admin cannot write: check that the user is in the intended group and that the group ACL includes write.
- ACL entry appears but is ineffective: inspect the mask.

## 10. SOC application

RBAC protects SIEM dashboards, alert rules, evidence stores and Linux directories. Analysts should generally read and investigate; administrators should make approved configuration changes.

## 11. Limitations and security considerations

Linux file ACLs are not the same as application-level Elastic roles. Review group memberships regularly, test effective access and record administrative changes. Avoid changing directory ownership as a shortcut when the intended control is group or ACL-based access.

## 12. Knowledge check

1. What is the difference between authentication and authorization?
2. What does the ACL mask do?
3. Why should the analyst group not receive write permission to protected evidence?
