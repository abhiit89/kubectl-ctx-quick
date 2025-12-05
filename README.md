# kubectl-ctx-quick - README

A lightweight, beginner-friendly Kubernetes plugin for quickly switching between contexts without typing long commands.

## 🌟 Features

✨ **Interactive Mode**: Menu-driven context selection with numbered options  
⚡ **Direct Switching**: Switch to a context with a single command  
🎨 **Color-coded Output**: Easy-to-read colored terminal output  
📋 **Show Current**: Display your currently active context  
🚀 **No Dependencies**: Pure bash script, works everywhere kubectl works  
💻 **Cross-platform**: Linux, macOS, and Windows support

## Installation

### Via Krew (Recommended)

```bash
kubectl krew install ctx-quick
```

### Manual Installation

#### Download Pre-built Binary

```bash
# Download the latest release (choose your platform)
wget https://github.com/abhiit89/kubectl-ctx-quick/releases/download/v1.0.0/kubectl-ctx-quick-linux-amd64.tar.gz

# Extract
tar xzf kubectl-ctx-quick-linux-amd64.tar.gz

# Make executable and install
chmod +x kubectl-ctx-quick
sudo mv kubectl-ctx-quick /usr/local/bin/
```

#### Build from Source

```bash
# Clone the repository
git clone https://github.com/abhiit89/kubectl-ctx-quick.git
cd kubectl-ctx-quick

# Make executable
chmod +x kubectl-ctx-quick

# Install
sudo mv kubectl-ctx-quick /usr/local/bin/
```

## Usage

### Interactive Mode

List all available contexts and select one interactively:

```bash
kubectl ctx-quick
```

Output:
```
Available contexts:
  1) docker-desktop
  2) ✓ minikube (current)
  3) kind-prod
  4) eks-staging

Select a context (1-4), or press Ctrl+C to cancel: 1
✓ Switched to context: docker-desktop
```

### Direct Switch

Switch to a specific context directly:

```bash
kubectl ctx-quick docker-desktop
```

Output:
```
✓ Switched to context: docker-desktop
```

### Show Current Context

Display your currently active context:

```bash
kubectl ctx-quick --current
```

Output:
```
Current context: kind-prod
```

### Help

Display help information:

```bash
kubectl ctx-quick --help
```

## Examples

```bash
# Example 1: Interactive selection
$ kubectl ctx-quick
Available contexts:
  1) docker-desktop
  2) minikube
  3) kind-dev

Select a context (1-3): 2
✓ Switched to context: minikube

# Example 2: Direct switch (no menu)
$ kubectl ctx-quick eks-prod
✓ Switched to context: eks-prod

# Example 3: Check current context
$ kubectl ctx-quick --current
Current context: eks-prod

# Example 4: Use in a script
if kubectl ctx-quick kind-dev; then
    kubectl apply -f deployment.yaml
fi
```

## Why Use kubectl-ctx-quick?

### Faster than Standard kubectl

```bash
# Standard way (33 characters, 4 words)
kubectl config use-context docker-desktop

# With kubectl-ctx-quick (8 characters, 1 word)
kubectl ctx-quick docker-desktop
```

### Beginner-Friendly

Interactive mode helps new users discover available contexts without memorizing names.

### Developer Productivity

Context switching is a frequent operation. This plugin optimizes for the most common use case.

### Learning Tool

The bash implementation is simple enough to understand and modify. Great for learning how kubectl plugins work.

## How It Works

The plugin is a single bash script that:

1. Parses command-line arguments
2. Reads your kubeconfig file using `kubectl config`
3. Lists available contexts or switches to one
4. Provides colored output for better readability

No external dependencies beyond kubectl and bash, which are already on your system.

## Requirements

- kubectl (v1.12+)
- bash (v4+)
- A configured kubeconfig with at least one context

## Troubleshooting

### Plugin not found

```bash
# Ensure the plugin is in your PATH
which kubectl-ctx-quick

# If not found, check installation location
ls -la /usr/local/bin/kubectl-ctx-quick

# Verify it's executable
chmod +x /usr/local/bin/kubectl-ctx-quick
```

### "No contexts found"

Your kubeconfig has no contexts. Create one:

```bash
# View your kubeconfig
kubectl config view

# Add a context
kubectl config set-context my-context --cluster=my-cluster --user=my-user
```

### Permission Denied

Make the script executable:

```bash
chmod +x kubectl-ctx-quick
```

### "Context not found" when switching

Check available contexts:

```bash
kubectl config get-contexts
```

## Development

### Clone Repository

```bash
git clone https://github.com/abhiit89/kubectl-ctx-quick.git
cd kubectl-ctx-quick
```

### Make Changes

Edit the `kubectl-ctx-quick` script:

```bash
vim kubectl-ctx-quick
```

### Test Locally

```bash
# Make executable
chmod +x ./kubectl-ctx-quick

# Test directly
./kubectl-ctx-quick --help

# Or add to PATH temporarily
export PATH="$PWD:$PATH"
kubectl ctx-quick --help
```

### Contribute

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and test
4. Commit: `git commit -am 'Add my feature'`
5. Push: `git push origin feature/my-feature`
6. Create a Pull Request

## Roadmap

Potential future enhancements:

- [ ] Fuzzy search for context names
- [ ] Context aliases/bookmarks
- [ ] Config file for settings
- [ ] Bash/zsh completion
- [ ] Python version with richer features
- [ ] Integration with namespace switching

## License

MIT License - Feel free to use, modify, and distribute

## Contributing

Contributions are welcome! Please open issues for bugs or feature requests, and submit pull requests for improvements.

## Support

For issues, questions, or suggestions:

1. Check existing GitHub issues
2. Create a new issue with details
3. Include kubectl version: `kubectl version --client`
4. Include OS and shell: `uname -a && echo $SHELL`

## Acknowledgments

Built as a learning project demonstrating kubectl plugin development using Krew.

---

**Happy context switching! 🚀**