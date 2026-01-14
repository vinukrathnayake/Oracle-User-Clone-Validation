# 🔍 User Clone Validation & Repair - Oracle SQL Script

This script validates that a target Oracle user (`NEW_USER`) has all the privileges of a source user (`CLONE_FROM_USER`). It checks:
- ✅ Role Privileges (`DBA_ROLE_PRIVS`)
- ✅ System Privileges (`DBA_SYS_PRIVS`)
- ✅ Table Privileges (`DBA_TAB_PRIVS`)

If the target user is missing privileges, the script **automatically generates the SQL `GRANT` statements** required to fix the discrepancies.

---

## 📋 How It Works

1.  **Comparison**: The script calculates the count of privileges for both the source and target users.
2.  **Validation**:
    -   If the target user has *at least* the same number of privileges as the source user in all categories, it is considered **SUCCESSFUL**.
    -   If the target user has fewer privileges in any category, it is considered **UNSUCCESSFUL**.
3.  **Remediation**: In case of failure, the script identifies exactly which privileges are missing (using `MINUS` operations) and prints the `GRANT` commands to add them.

---

## 📌 Variables

The script uses substitution variables which you will be prompted to enter:

| Variable          | Description                                      |
| ----------------- | ------------------------------------------------ |
| `NEW_USER`        | Username of the target (cloned) user             |
| `CLONE_FROM_USER` | Username of the original source user             |

*Note: The script handles case-sensitivity automatically (converts inputs to uppercase).*

---

## ⚙️ How to Run

1.  Connect to the Oracle database using `sqlplus`:
    ```bash
    sqlplus sys@YOUR_DB as sysdba
    ```

2.  Execute the script:
    ```sql
    @userclone-validation.sql
    ```

3.  Enter the requested usernames when prompted.

---

## 📦 Output Examples

### ✅ Scenario 1: Validation Successful
If the `NEW_USER` has all privileges (or more) than `CLONE_FROM_USER`:

```text
----------------
GRANT SUCCESSFUL
----------------
```

### ❌ Scenario 2: Missing Privileges
If the `NEW_USER` is missing privileges, the script will output:

```text
------------------------------------------------------------
GRANT UNSUCCESSFUL IN CHECKS GRANT THE FOLLOWING PERMISSIONS
------------------------------------------------------------
GRANT CONNECT TO MY_NEW_USER;
GRANT CREATE SESSION TO MY_NEW_USER;
GRANT SELECT ON HR.EMPLOYEES TO MY_NEW_USER;
```

**Action:** Copy and run the generated `GRANT` statements to sync the privileges.

---

## 🔐 Requirements

-   Oracle Database access with **DBA privileges**.
-   Access to `DBA_ROLE_PRIVS`, `DBA_SYS_PRIVS`, and `DBA_TAB_PRIVS` views.

---

## ✍️ Author Notes

Use this script after performing a manual or automated user clone operation to ensure privilege parity between the original and new user.

---

## 🪪 License

This script is distributed under the MIT License. Use freely with attribution.
