# DNF Cheat Sheet

Reference for `dnf`, the Fedora/RHEL/CentOS package manager.

## Package Installation & Removal
```bash
sudo dnf install package_name        # Install a package
sudo dnf install pkg1 pkg2 pkg3      # Install multiple packages
sudo dnf remove package_name         # Remove a package
sudo dnf autoremove                  # Remove unused dependencies
sudo dnf install ./package.rpm       # Install a local .rpm file
```

## System Update
```bash
sudo dnf check-update                # Check for available updates (no changes)
sudo dnf upgrade                     # Upgrade all installed packages
sudo dnf upgrade package_name        # Upgrade a specific package
sudo dnf update                      # Alias for upgrade
sudo dnf distro-sync                 # Sync installed pkgs to match repo versions exactly
```

## Searching & Info
```bash
dnf search keyword                   # Search available packages
dnf info package_name                # Show detailed info on a package
dnf list installed                   # List all installed packages
dnf list available                   # List all available packages
dnf list updates                     # List packages with available updates
dnf repoquery -l package_name        # List files installed by a package
dnf provides /path/to/file           # Find which package owns a file
```

## Querying Installed Packages
```bash
rpm -qa                              # List all installed packages (rpm-level)
dnf list installed | grep pkg_name   # Check if a specific package is installed
dnf repoquery --userinstalled        # List explicitly installed packages
```

## Cleanup & Maintenance
```bash
sudo dnf clean all                   # Clear all cached data (metadata + packages)
sudo dnf clean packages               # Clear only cached package files
sudo dnf autoremove                  # Remove orphaned dependency packages
sudo dnf mark install package_name   # Mark package as explicitly installed
sudo dnf mark remove package_name    # Unmark package as explicitly installed
```

## Downloading Without Installing
```bash
sudo dnf download package_name       # Download .rpm only, don't install (needs dnf-plugins-core)
sudo dnf install --downloadonly package_name  # Download but keep as pending install
```

## Repositories
```bash
dnf repolist                         # List enabled repositories
dnf repolist all                     # List all repos (enabled + disabled)
sudo dnf config-manager --add-repo <url>       # Add a new repo
sudo dnf config-manager --set-enabled repo_id  # Enable a repo
sudo dnf config-manager --set-disabled repo_id # Disable a repo
```

## Fixing Issues
```bash
sudo dnf history                     # Show transaction history
sudo dnf history undo <id>           # Undo a specific transaction
sudo dnf history rollback <id>       # Roll back to a specific transaction state
sudo rm /var/run/dnf.pid             # Remove stale lock file (if dnf crashed)
```

## Useful Flags to Combine
```bash
-y                                    # Auto-confirm prompts (--assumeyes)
--best                                # Ensure only best-version packages are used
--allowerasing                        # Allow removing conflicting packages to resolve deps
-x package_name                       # Exclude a package from an operation
```

## Bonus: Groups
```bash
dnf group list                        # List available package groups
sudo dnf group install "Group Name"   # Install a package group
sudo dnf group remove "Group Name"    # Remove a package group
```