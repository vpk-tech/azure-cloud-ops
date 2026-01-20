# User Creation on App Server 3 (Stratos Datacenter)
**Server and user Details --** https://kodekloudhub.github.io/kodekloud-engineer/docs/projects/nautilus#infrastructure-details

## Objective
Create a Linux user with a specific UID and a custom home directory on **App Server 3** in the Stratos Datacenter.

## Requirements
- **Username:** `javed`
- **UID:** `1242`
- **Home Directory:** `/var/www/javed`
- **Server:** `stapp03`

---

## Pre-check

### Verify UID Availability
Before creating the user, ensure the UID is not already in use.

```bash
getent passwd 1242
```
**Expected behavior**

+ No output → UID is available

+ Output returned → UID is already assigned

## Steps

### 1. Connect to App Server 3
```bash
ssh banner@stapp03
```

### 2. Create User
```bash
sudo useradd -u 1242 -d /var/www/javed -m javed
```
**Command breakdown:**

-u 1242 → Assigns a unique user ID

-d /var/www/javed → Sets a custom home directory

-m → Creates the home directory if it does not exist



### 3. Verification

Verify user identity

``` bash id javed ```

Verify /etc/passwd entry

``` getent passwd javed ```

Verify home directory

``` bash ls -ld /var/www/javed ```

## Notes

+ Administrative (sudo) privileges are required.

+ In real environments, UID collisions cause:

  1. File ownership chaos

  2. Broken permissions


  
