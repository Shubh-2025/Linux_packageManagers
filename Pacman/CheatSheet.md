# Pacman Cheat Sheet

Reference for `pacman`, the Arch Linux package manager.

## Package Installation & Removal
```bash
sudo pacman -S package_name          # Install a package
sudo pacman -S pkg1 pkg2 pkg3        # Install multiple packages
sudo pacman -R package_name          # Remove a package (keep dependencies)
sudo pacman -Rs package_name         # Remove package + unused dependencies
sudo pacman -Rns package_name        # Remove package + dependencies + config files
sudo pacman -Rdd package_name        # Force remove (ignore dependency checks)
```

## System Update
```bash
sudo pacman -Syu                     # Sync repos + full system upgrade
sudo pacman -Sy                      # Sync package databases only (don't do this alone)
sudo pacman -Syy                     # Force refresh package databases
sudo pacman -Syyu                    # Force refresh + upgrade
```

## Searching & Info
```bash
pacman -Ss keyword                   # Search repos for a package
pacman -Si package_name              # Show detailed info from repo
pacman -Qs keyword                   # Search installed packages
pacman -Qi package_name              # Show detailed info on installed package
pacman -Ql package_name              # List files installed by a package
pacman -F filename                   # Find which package owns a file (needs pacman-contrib/pkgfile)
```

## Querying Installed Packages
```bash
pacman -Q                            # List all installed packages
pacman -Qe                           # List explicitly installed packages
pacman -Qd                           # List packages installed as dependencies
pacman -Qdt                          # List orphaned packages (unused deps)
pacman -Qm                           # List foreign/AUR packages (not in repos)
pacman -Qn                           # List native packages (from repos)
pacman -Qo /path/to/file             # Find which package owns a specific file
```

## Cleanup & Maintenance
```bash
sudo pacman -Sc                      # Clean cached packages (keep installed + recent)
sudo pacman -Scc                     # Clean ALL cached packages (aggressive)
sudo pacman -Rns $(pacman -Qtdq)     # Remove all orphaned packages
sudo pacman -D --asdeps package_name # Mark package as a dependency
sudo pacman -D --asexplicit package_name  # Mark package as explicitly installed
```

## Downloading Without Installing
```bash
sudo pacman -Sw package_name         # Download package only, don't install
```

## Cache & Database
```bash
sudo pacman -Sc                      # Clear old cached packages
sudo pacman -Fy                      # Update the file database (for -F search)
sudo rm /var/lib/pacman/db.lck       # Remove stale lock file (if pacman crashed)
```

## Useful Flags to Combine
```bash
--noconfirm                          # Skip confirmation prompts
--needed                             # Skip reinstalling up-to-date packages
-S --needed pkg1 pkg2                # Install only if not already installed
```

## Bonus: yay (AUR helper) equivalents
```bash
yay -S package_name                  # Install from repo or AUR
yay -Syu                             # Update system + AUR packages
yay -Ss keyword                      # Search repo + AUR
```