# Base Devcontainer Template

Minimal devcontainer configuration with NixOS home-manager integration.

## Usage

1. Copy the `.devcontainer` folder to your project root
2. Update `NIXOS_CONFIG_GITHUB` in `devcontainer.json` to your repo
3. Open in VS Code with Dev Containers extension

## What's Included

- Debian base with Nix installed
- Home-manager activation on startup
- VS Code extensions for Nix development
- Persistent Nix store volume

## Customization

Edit `devcontainer.json` to:
- Add more VS Code extensions
- Change the package set (`NIXOS_PACKAGES`)
- Add port forwarding
- Mount additional volumes