# Backstage Devcontainer Template

Optimized devcontainer for Backstage development with NixOS integration.

## Usage

1. Copy the `.devcontainer` folder to your Backstage project root
2. Update `NIXOS_CONFIG_GITHUB` in `devcontainer.json` to your repo
3. Open in VS Code with Dev Containers extension

## What's Included

- Everything from base template
- PostgreSQL client and build tools
- Node.js and Yarn via home-manager
- Port forwarding for Backstage (3000, 7007)
- Node modules volume for better performance
- Development aliases (dev, build, test, lint)

## Ports

- `3000` - Frontend development server
- `7007` - Backend API server
- `9229` - Node.js debugger

## Customization

The Dockerfile extends the base image with Backstage-specific tools. Modify it to add more system packages if needed.