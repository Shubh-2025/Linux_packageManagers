# Zypper Cheat Sheet
Reference for `zypper`, the openSUSE/SUSE package manager.

## Package Installation & Removal
```bash
sudo zypper install package_name        # Install a package
sudo zypper install pkg1 pkg2 pkg3      # Install multiple packages
sudo zypper remove package_name         # Remove a package
sudo zypper remove --clean-deps package_name  # Remove package + unused deps
sudo zypper install ./package.rpm       # Install a local .rpm file
```

## System Update
```bash
sudo zypper refresh                     # Refresh repository metadata
sudo zypper update                      # Upgrade installed packages (respects vendor/version locks)
sudo zypper update package_name         # Upgrade a specific package
sudo zypper dist-upgrade                # Full distribution upgrade (handles version bumps)
sudo zypper patch                       # Apply official patches (security/bugfix updates)
```

## Searching & Info
```bash
zypper search keyword                   # Search available packages
zypper se -s keyword                    # Search and show package status/repo
zypper info package_name                # Show detailed info on a package
zypper search --installed-only          # List all installed packages
zypper packages --repo repo_alias       # List packages available in a specific repo
zypper what-provides /path/to/file      # Find which package owns a file
```

## Querying Installed Packages
```bash
rpm -qa                                 # List all installed packages (rpm-level)
zypper se -i keyword                    # Search only among installed packages
zypper info --requires package_name     # Show dependencies of a package
```

## Cleanup & Maintenance
```bash
sudo zypper clean --all                 # Clear all cached data (metadata + packages)
sudo zypper packages --unneeded         # List orphaned/unneeded packages
sudo zypper remove --clean-deps $(zypper packages --unneeded -i | awk '{print $5}')  # Remove unneeded pkgs
```

## Downloading Without Installing
```bash
sudo zypper install --download-only package_name  # Download .rpm only, don't install
sudo zypper source-download                        # Download source packages for installed pkgs
```

## Repositories
```bash
zypper repos                            # List enabled repositories
zypper repos -d                         # List all repos (enabled + disabled)
sudo zypper addrepo <url> repo_alias    # Add a new repo
sudo zypper modifyrepo --enable repo_alias   # Enable a repo
sudo zypper modifyrepo --disable repo_alias  # Disable a repo
sudo zypper removerepo repo_alias       # Remove a repo
```

## Fixing Issues
```bash
zypper history                          # Show transaction history (from log)
sudo zypper verify                      # Verify package dependency consistency
sudo zypper install-new-recommends      # Install newly recommended packages after kernel/driver changes
sudo rm /var/run/zypp.pid               # Remove stale lock file (if zypper crashed)
```

## Useful Flags to Combine
```bash
-y                                       # Auto-confirm prompts (--non-interactive)
--no-recommends                          # Skip installing recommended (non-required) packages
--force-resolution                       # Force dependency resolver to auto-resolve conflicts
-n package_name                          # Non-interactive install of a specific package
--dry-run                                # Simulate the operation without making changes
```

## Bonus: Patterns (Groups)
```bash
zypper patterns                          # List available patterns (package groups)
sudo zypper install -t pattern pattern_name   # Install a pattern
sudo zypper remove -t pattern pattern_name    # Remove a pattern
```