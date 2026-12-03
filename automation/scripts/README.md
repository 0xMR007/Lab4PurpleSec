# Automation scripts - Lab4PurpleSec

This directory contains the scripts used to automate and provision the lab.

## 📁 Structure

```
scripts/
├── bootstrap-ansible.sh          # Ansible installation via apt
├── bootstrap-external.sh         # External repository setup
├── verify-provisioning.sh        # Provisioning check
├── check-wsl.ps1                # WSL check (Windows)
├── check-wsl.sh                 # WSL check (Bash)
├── fix-guest-additions.ps1      # Guest Additions fix
├── fix-guest-additions.sh       # Guest Additions fix
├── get-vagrant-ports.sh         # Display Vagrant ports
├── init.ps1                     # Initialisation (PowerShell)
├── init.sh                      # Initialisation (Bash)
├── setup-ansible-windows.ps1    # Ansible setup on Windows
├── vagrant-helpers.ps1          # Vagrant helper functions (PowerShell)
└── vagrant-helpers.sh           # Vagrant helper functions (Bash)
```

---

## 🔧 Main scripts

### bootstrap-ansible.sh

**Purpose:** Installs Ansible and its dependencies with `apt` (not `pip`) to avoid PEP 668 conflicts.

**Usage:**

```bash
# Called automatically by Vagrant
vagrant provision dmz-web01-lin --provision-with bootstrap-ansible

# Manually from the VM
sudo /vagrant/scripts/bootstrap-ansible.sh
```

**Compatible with:**

- Debian 12 (Bookworm)
- Ubuntu 22.04+ (Jammy)
- Kali Linux 2024.x

**Features:**

- ✅ Idempotent installation (can be run again safely)
- ✅ Automatic management of the Ansible repositories
- ✅ Automatic distribution detection
- ✅ Robust error handling
- ✅ Coloured, informative logs

**Exit codes:**

- `0`: Success
- `1`: Distribution detection error
- `2`: Privilege error (root required)
- `3`: Ansible installation error

---

### verify-provisioning.sh

**Purpose:** Checks that Ansible provisioning succeeded by testing configurations, services and packages.

**Usage:**

```bash
# From the Windows host
vagrant ssh dmz-web01-lin -c "sudo /vagrant/scripts/verify-provisioning.sh"

# From the VM
sudo /vagrant/scripts/verify-provisioning.sh
```

**Tests performed:**

- ✅ System packages (Python, Git, cURL, Wget)
- ✅ Running services (SSH, Docker, Wazuh)
- ✅ Listening ports (22, 443, 1514, 1515, 55000)
- ✅ Files and directories (`/opt/webapps`, `/etc/hosts`)
- ✅ Network configuration

**Tests per VM:**

| VM               | Specific tests                            |
| ---------------- | ----------------------------------------- |
| `dmz-web01-lin`  | Docker, Docker Compose, web directories   |
| `lan-siem-lin`   | Wazuh Manager, Indexer, Dashboard         |
| `lan-attack-lin` | Kali tools (Nmap, Metasploit, SQLMap)     |
| `wan-attack-lin` | Kali tools (Nmap, Metasploit, SQLMap)     |
| `lan-test-lin`   | Common tests only                         |

**Exit codes:**

- `0`: All tests passed
- `1`: At least one test failed

---

### bootstrap-external.sh

**Purpose:** Gives instructions and optionally clones the external repositories (GOAD, Metasploitable3).

**Usage:**

```bash
# Interactive mode
./scripts/bootstrap-external.sh

# Automatic mode (no cloning)
./scripts/bootstrap-external.sh --auto
```

**Managed repositories:**

- GOAD (Game Of Active Directory)
- Metasploitable3

---

## 🛠️ Utility scripts

### check-wsl.ps1 / check-wsl.sh

**Purpose:** Checks that WSL is installed and correctly configured on Windows.

**Usage:**

```powershell
# PowerShell
.\scripts\check-wsl.ps1
```

```bash
# Bash (WSL or Linux)
./scripts/check-wsl.sh
```

---

### fix-guest-additions.ps1 / fix-guest-additions.sh

**Purpose:** Fixes VirtualBox Guest Additions issues.

**Usage:**

```powershell
# PowerShell (from the host)
.\scripts\fix-guest-additions.ps1 dmz-web01-lin
```

```bash
# Bash (from the VM)
sudo /vagrant/scripts/fix-guest-additions.sh
```

---

### get-vagrant-ports.sh

**Purpose:** Displays the ports forwarded by Vagrant.

**Usage:**

```bash
./scripts/get-vagrant-ports.sh
```

---

### init.ps1 / init.sh

**Purpose:** Initialises the automation environment (checks, dependencies).

**Usage:**

```powershell
# PowerShell
.\scripts\init.ps1
```

```bash
# Bash
./scripts/init.sh
```

---

### setup-ansible-windows.ps1

**Purpose:** Sets up Ansible on Windows (through WSL).

**Usage:**

```powershell
.\scripts\setup-ansible-windows.ps1
```

---

### vagrant-helpers.ps1 / vagrant-helpers.sh

**Purpose:** Helper functions for Vagrant (to be sourced).

**Usage:**

```powershell
# PowerShell
. .\scripts\vagrant-helpers.ps1
Get-VagrantStatus
```

```bash
# Bash
source ./scripts/vagrant-helpers.sh
vagrant_status
```

---

## 📝 Conventions

### Script naming

- `.ps1`: PowerShell scripts (Windows)
- `.sh`: Bash scripts (Linux/WSL)

### Output styles

The scripts use coloured logs:

- 🔵 **[INFO]**: Information
- 🟢 **[✓]**: Success
- 🟡 **[!]**: Warning
- 🔴 **[✗]**: Error

### Exit codes

- `0`: Success
- `1-10`: Generic errors
- `11-20`: Dependency errors
- `21-30`: Configuration errors

---

## 🧪 Tests

To test the scripts one by one:

```bash
# Test bootstrap-ansible
vagrant ssh dmz-web01-lin -c "sudo /vagrant/scripts/bootstrap-ansible.sh"

# Test verify-provisioning
vagrant ssh dmz-web01-lin -c "sudo /vagrant/scripts/verify-provisioning.sh"

# Test bootstrap-external
./scripts/bootstrap-external.sh --auto
```

---

## 🐛 Troubleshooting

### A script does not run

**Check the permissions:**

```bash
# From the Windows host (Git Bash or WSL)
chmod +x scripts/*.sh

# From the VM
sudo chmod +x /vagrant/scripts/*.sh
```

### "Line endings" error

If you see `^M` or `\r\n` errors:

```bash
# Convert line endings (DOS → Unix)
dos2unix scripts/*.sh

# Or manually
sed -i 's/\r$//' scripts/*.sh
```

### Verbose logs

To enable verbose logs, add at the start of the script:

```bash
# Debug mode
set -x

# Or
bash -x /vagrant/scripts/script.sh
```

---

## 📚 Resources

- **automation/README.md** - Automation documentation
- **automation/ansible/README.md** - Ansible documentation
- **../docs/SETUP/** - Manual installation guides

---

## 🔗 Useful links

- [Vagrant Documentation](https://www.vagrantup.com/docs)
- [Ansible Documentation](https://docs.ansible.com/)
- [Bash Best Practices](https://google.github.io/styleguide/shellguide.html)
- [PowerShell Best Practices](https://docs.microsoft.com/en-us/powershell/scripting/developer/cmdlet/cmdlet-development-guidelines)

---

**Last updated:** 2024-11-20
