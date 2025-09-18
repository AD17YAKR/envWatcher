# Development & Deployment Guide

## 🚀 Local Development

### Prerequisites
- Node.js (v16 or higher)
- VS Code
- Git

### Setup
```bash
# Clone and install dependencies
git clone https://github.com/AD17YAKR/envWatcher.git
cd envWatcher
npm install
```

### Development Commands
```bash
# Compile TypeScript
npm run compile

# Watch mode (auto-compile on changes)
npm run watch

# Lint code
npm run lint
```

## 🧪 Testing Locally

### Method 1: Extension Development Host
1. Open project in VS Code
2. Press `F5` or `Ctrl+Shift+P` → "Debug: Start Debugging"
3. New VS Code window opens with extension loaded
4. Test all features in the new window

### Method 2: Install Local Package
```bash
# Build extension package
npm install -g vsce
vsce package

# Install the generated .vsix file
code --install-extension env-watcher-0.1.1.vsix
```

### Test Scenarios
1. **Basic functionality:**
   - Create `.env` file
   - Start dev server (`npm run dev`)
   - Modify `.env` → server should restart

2. **Configuration testing:**
   - Test different `watchFile` patterns
   - Test custom `restartCommand`
   - Test `autoRestart` toggle

3. **Edge cases:**
   - No server running
   - Multiple terminals
   - Rapid file changes

## 📦 Building Extension Package

### Install VSCE (VS Code Extension Manager)
```bash
npm install -g vsce
```

### Create Package
```bash
# Generate .vsix package
vsce package

# Output: env-watcher-0.1.1.vsix
```

### Test Package Locally
```bash
# Install from package
code --install-extension env-watcher-0.1.1.vsix

# Uninstall for testing
code --uninstall-extension DebugSoul.env-watcher
```

## 🌐 Marketplace Deployment

### 1. Setup Publisher Account
- Visit [Visual Studio Marketplace](https://marketplace.visualstudio.com/manage)
- Sign in with Microsoft account
- Create publisher profile (if not exists)

### 2. Get Personal Access Token
- Go to [Azure DevOps](https://dev.azure.com)
- User Settings → Personal Access Tokens
- Create token with **Marketplace (manage)** scope
- Copy token securely

### 3. Login to VSCE
```bash
vsce login DebugSoul
# Enter your Personal Access Token when prompted
```

### 4. Publish Extension
```bash
# Publish current version
vsce publish

# Or publish with version bump
vsce publish patch  # 0.1.1 → 0.1.2
vsce publish minor  # 0.1.1 → 0.2.0
vsce publish major  # 0.1.1 → 1.0.0
```

### 5. Verify Deployment
- Check [marketplace listing](https://marketplace.visualstudio.com/items?itemName=DebugSoul.env-watcher)
- Install from marketplace: `ext install DebugSoul.env-watcher`

## 🔄 Update Workflow

### Version Update Process
1. **Update version in package.json**
2. **Update CHANGELOG/README if needed**
3. **Test locally**
4. **Build and test package**
5. **Publish to marketplace**

```bash
# Complete update workflow
npm version patch
npm run compile
vsce package
# Test the .vsix file
vsce publish
```

## 🛠️ Development Tips

### Debugging
- Use `console.log()` in extension code
- Check "Developer Tools" in Extension Development Host
- Use VS Code debugger with breakpoints

### File Structure
```
envWatcher/
├── src/
│   ├── extension.ts      # Main extension entry
│   ├── fileWatcher.ts    # File watching logic
│   ├── notificationManager.ts
│   └── terminalManager.ts
├── package.json          # Extension manifest
├── tsconfig.json         # TypeScript config
└── README.md            # Extension documentation
```

### Key Files to Modify
- `package.json` - Extension metadata, commands, settings
- `src/extension.ts` - Main extension logic
- `README.md` - Marketplace description

## 📋 Pre-Publish Checklist

- [ ] All features working locally
- [ ] Version number updated
- [ ] README.md updated with new features
- [ ] No console.log statements in production code
- [ ] Extension icon present (logo.png)
- [ ] Repository URL correct in package.json
- [ ] Keywords optimized for discoverability
- [ ] License file present

## 🚨 Troubleshooting

### Common Issues
- **"Publisher not found"** → Run `vsce login <publisher-name>`
- **"Invalid token"** → Generate new Personal Access Token
- **"Version already exists"** → Increment version number
- **Extension not loading** → Check `activationEvents` in package.json

### Useful Commands
```bash
# Check current login
vsce ls-publishers

# Show package info
vsce show DebugSoul.env-watcher

# Unpublish version (use carefully!)
vsce unpublish DebugSoul.env-watcher@0.1.1
```

## 📈 Post-Deployment

### Monitor Extension
- Track downloads/installs on marketplace
- Monitor GitHub issues
- Respond to user reviews
- Plan feature updates based on feedback

### Maintenance
- Regular dependency updates
- VS Code API compatibility
- Bug fixes and improvements
- Feature enhancements