# APT Cheat Sheet

Reference for apt/apt-get, the Debian/Ubuntu package manager.

## Package Installation & Removal
```bash
sudo apt install package_name        # Install a package
sudo apt install pkg1 pkg2 pkg3      # Install multiple packages
sudo apt remove package_name         # Remove a package (keep config files)
sudo apt purge package_name          # Remove package + config files
sudo apt autoremove                  # Remove unused dependencies
sudo apt autoremove --purge          # Remove unused deps + their configs
```

## System Update
```bash
sudo apt update                      # Refresh package index (does NOT upgrade)
sudo apt upgrade                     # Upgrade all installed packages
sudo apt full-upgrade                # Upgrade + handle changing dependencies (may remove pkgs)
sudo apt dist-upgrade                # Older alias for full-upgrade
```

## Searching & Info
```bash
apt search keyword                   # Search available packages
apt show package_name                # Show detailed info on a package
apt list --installed                 # List all installed packages
apt list --upgradable                # List packages with available updates
dpkg -L package_name                 # List files installed by a package
dpkg -S /path/to/file                # Find which package owns a file
```

## Querying Installed Packages
```bash
dpkg -l                              # List all installed packages (dpkg-level)
dpkg -l | grep package_name          # Check if a specific package is installed
apt-mark showmanual                  # List explicitly installed packages
apt-mark showauto                    # List packages installed as dependencies
```

## Cleanup & Maintenance
```bash
sudo apt clean                       # Clear the entire local package cache
sudo apt autoclean                   # Clear only outdated cached packages
sudo apt autoremove                  # Remove orphaned dependency packages
sudo apt-mark auto package_name      # Mark package as a dependency
sudo apt-mark manual package_name    # Mark package as explicitly installed
```

## Downloading Without Installing
```bash
apt download package_name            # Download .deb only, don't install
sudo apt install --download-only package_name  # Download but keep as pending install
```

## Fixing Issues
```bash
sudo apt --fix-broken install        # Fix broken dependencies
sudo dpkg --configure -a             # Resume/fix interrupted dpkg installs
sudo rm /var/lib/dpkg/lock*          # Remove stale lock files (if apt crashed)
```

## Useful Flags to Combine
```bash
-y                                    # Auto-confirm prompts (--yes)
--no-install-recommends               # Skip installing "recommended" packages
-s                                     # Simulate/dry-run (no changes made)
```

## Bonus: .deb files & other tools
```bash
sudo dpkg -i package.deb             # Install a local .deb file
sudo apt install -f                  # Fix missing deps after a dpkg -i failure
snap install package_name            # Install via snap (if snapd is used)
```