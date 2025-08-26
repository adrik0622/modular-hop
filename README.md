# SSH Hop Script  
*A flexible Expect script for automating SSH connections through multiple proxy jumps with optional privilege elevation.*

---

## Overview
This script automates SSH connections in environments where SSH keys are not permitted, handling multiple proxy jumps (as configured in your SSH config) and providing optional root elevation at the destination host.

---

## Features
- Handles multiple SSH proxy jumps automatically  
- Single password prompt for all authentication needs  
- Optional root elevation with `-r` flag  
- Compatible with standard SSH configuration files  
- Works on any system with Expect installed  

---

## Requirements
- **Expect** (typically pre-installed on most Linux systems)  
- Properly configured SSH config file with ProxyJump settings  

---

## Installation
1. Place the script in your PATH (e.g., `~/.local/bin/`)  
2. Make it executable:  
   ```bash
   chmod +x ~/.local/bin/modular-hop.exp
   ```

---

## Usage
```bash
./modular-hop.exp <destination> [-r]
```

### Arguments
- `<destination>`: The target hostname (as defined in your SSH config)  
- `-r` (optional): Elevate to root upon reaching the destination  

---

## SSH Configuration
Set up your SSH config (`~/.ssh/config`) with proxy jump configurations:

```ssh-config
Host jump-host
    HostName actual.jump.hostname
    User your_username

Host final-destination
    HostName actual.final.hostname
    User your_username
    ProxyJump jump-host
```

---

## Examples
Connect to `nonamepeak` without root elevation:  
```bash
./modular-hop.exp nonamepeak
```

Connect to `nonamepeak` with root elevation:  
```bash
./modular-hop.exp nonamepeak -r
```

Connect to a different host with root privileges:  
```bash
./modular-hop.exp other-host -r
```

---

## Creating Aliases
For convenience, add to your shell configuration (`~/.bashrc` or `~/.zshrc`):

```bash
alias peak='~/.local/bin/modular-hop.exp nonamepeak'
alias peak-root='~/.local/bin/modular-hop.exp nonamepeak -r'
alias other-host='~/.local/bin/modular-hop.exp other-host'
```

---

## How It Works
1. Prompts for your password once  
2. Initiates SSH connection to the specified destination  
3. Handles all intermediate proxy jumps automatically  
4. Provides password to any authentication prompts  
5. Optionally elevates to root with `sudo` if `-r` flag is specified  
6. Returns interactive shell control to the user  

---

## Security Notes
- Your password is handled in memory only and not stored  
- The script relies on your SSH config for secure connection settings  
- Consider setting appropriate file permissions on the script  

---

## Troubleshooting
- Ensure your SSH config is properly set up with correct `ProxyJump` directives  
- Verify you have `sudo` privileges on the destination host if using the `-r` flag  
- Check that Expect is installed on your system  

---

## Limitations
- Requires the same password for all hops and sudo elevation  
- Dependent on proper SSH configuration  
- Doesn't handle SSH key-based authentication (by design for this use case)  

---

## License
This script is provided *as-is* for personal use. Modify as needed for your environment.

