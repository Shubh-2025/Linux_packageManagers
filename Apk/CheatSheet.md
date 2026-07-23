# APK Cheat Sheet
Reference for `apk`, the Alpine Linux package manager.

## Package Installation & Removal
```bash
sudo apk add package_name               # Install a package
sudo apk add pkg1 pkg2 pkg3             # Install multiple packages
sudo apk del package_name               # Remove a package
sudo apk del --purge package_name       # Remove a package + its config files
sudo apk add ./package.apk              # Install a local .apk file
```

## System Update
```bash
sudo apk update                         # Refresh repository metadata
sudo apk upgrade                        # Upgrade all installed packages
sudo apk upgrade package_name           # Upgrade a specific package
sudo apk upgrade --available            # Reinstall/upgrade using only cached/available pkgs
sudo apk fix                            # Repair packages with missing deps or broken installs
```

## Searching & Info
```bash
apk search keyword                      # Search available packages
apk search -v keyword                   # Search with descriptions
apk info package_name                   # Show detailed info on a package
apk info -a package_name                # Show all info (deps, size, files, etc.)
apk info -L package_name                # List files installed by a package
apk info --who-owns /path/to/file       # Find which package owns a file
```

## Querying Installed Packages
```bash
apk info                                # List all installed packages
apk info -e package_name                # Check if a specific package is installed
apk info -d package_name                # Show dependencies of a package
apk info -r package_name                # Show reverse dependencies (what depends on it)
```

## Cleanup & Maintenance
```bash
sudo apk cache clean                    # Clear cached package files
sudo apk cache download                 # Sync cache dir with currently installed pkgs
apk list --orphaned                     # List orphaned packages
sudo apk del $(apk list --orphaned -q)  # Remove orphaned packages
```

## Downloading Without Installing
```bash
sudo apk fetch package_name             # Download package to current dir without installing
sudo apk fetch -o /path/to/dir package_name   # Download to a specific directory
```

## Repositories
```bash
cat /etc/apk/repositories               # List configured repositories
sudo vi /etc/apk/repositories           # Add/edit repos (edited manually, no subcommand)
sudo apk update                         # Refresh after editing repositories file
apk add package --repository=<url>      # Install from a specific repo directly
```

## Fixing Issues
```bash
sudo apk fix                            # Fix packages with broken dependencies
sudo apk fix --reinstall package_name   # Force reinstall a package
sudo apk verify                         # Verify integrity of installed packages
sudo rm /lib/apk/db/lock                # Remove stale lock file (if apk crashed)
```

## Useful Flags to Combine
```bash
--no-cache                               # Don't use local package cache (fetch fresh)
-q                                        # Quiet mode (minimal output)
-u                                        # Upgrade dependencies as needed during install
-v                                        # Verbose output
--allow-untrusted                         # Allow installing packages from untrusted repos
```

## Bonus: Virtual Packages (Groups)
```bash
sudo apk add --virtual .build-deps pkg1 pkg2   # Group packages under a virtual meta-package
sudo apk del .build-deps                       # Remove the whole virtual group at once
```