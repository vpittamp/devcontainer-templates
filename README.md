# Devcontainer Templates

Ready-to-use VS Code devcontainer templates with NixOS home-manager integration. These templates provide a consistent development environment across projects using your personal NixOS configuration.

## Features

✨ **VS Code Integration** - Full support for VS Code Remote SSH and Dev Containers
🏠 **Home-Manager** - Automatically applies your NixOS home configuration  
📦 **Nix Packages** - All your configured tools and dotfiles available
🔄 **Persistent Storage** - Nix store cached between container restarts
🐙 **GitHub Config** - Pull your nixos-config directly from GitHub
🚀 **Fast Startup** - Pre-built base images available

## Quick Start

1. **Choose a template** from the directories below
2. **Copy the `.devcontainer` folder** to your project root
3. **Update `NIXOS_CONFIG_GITHUB`** in `devcontainer.json` to point to your nixos-config repo
4. **Open in VS Code** using the Dev Containers extension

## Available Templates

### 📁 [base/](./base)
Minimal devcontainer with NixOS integration. Perfect for starting new projects.

### 📁 [backstage/](./backstage)  
Optimized for Backstage development with Node.js, Yarn, and build tools.

## Configuration

Each template's `devcontainer.json` supports these environment variables:

| Variable | Description | Default |
|----------|-------------|---------|
| `NIXOS_CONFIG_ACTIVATE` | Enable home-manager activation | `true` |
| `NIXOS_CONFIG_GITHUB` | Your nixos-config repo URL | `https://github.com/vpittamp/nixos-config` |
| `NIXOS_PACKAGES` | Package set to use | `essential` |

## Prerequisites

1. **Docker Desktop** or Docker Engine
2. **VS Code** with [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
3. **nixos-config repository** with a home configuration for user "code" (see below)

## Setting Up Your nixos-config

Your nixos-config repository needs a home configuration for the container user. Add this to your `flake.nix`:

```nix
homeConfigurations = {
  # ... your existing configs ...
  
  # For devcontainers (extends your main user config)
  code = self.homeConfigurations.your-username.extendModules {
    modules = [{
      home = {
        username = nixpkgs.lib.mkForce "code";
        homeDirectory = nixpkgs.lib.mkForce "/home/code";
      };
    }];
  };
};
```

## Building Custom Images

If you want to build your own images instead of using pre-built ones:

1. Clone [vpittamp/nixos-config](https://github.com/vpittamp/nixos-config)
2. Navigate to `devcontainer/base/`
3. Run `./build-nixos-devcontainer.sh`
4. Update your `docker-compose.yml` to use your local image

## Troubleshooting

### "No home configuration found for code"
Add a "code" user configuration to your nixos-config (see setup above)

### "VS Code Server prerequisites error"
The base image handles VS Code compatibility. Ensure you're using the latest image.

### Slow first startup
The first run builds your home-manager configuration. Subsequent starts use cached results.

## Contributing

Contributions welcome! Feel free to:
- Add new templates for different frameworks
- Improve existing configurations
- Report issues or suggestions

## License

MIT - Use these templates freely in your projects

## Related

- [vpittamp/nixos-config](https://github.com/vpittamp/nixos-config) - Example NixOS configuration with devcontainer support
- [xtruder/nix-devcontainer](https://github.com/xtruder/nix-devcontainer) - Original nix-devcontainer project