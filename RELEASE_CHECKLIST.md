# Release Checklist

## Pre-Release Changes

### 1. Update Version Number
- [ ] Update `version` in `package.json`
- [ ] Update version in `README.md` release notes section

### 2. Update Documentation
- [ ] Add new features to `README.md` under "Key Features"
- [ ] Update release notes in `README.md` with new version
- [ ] Update settings reference if new configurations added

### 3. Code Quality
- [ ] Run tests (if any)
- [ ] Check TypeScript compilation: `npm run compile`
- [ ] Verify all imports and exports

## Build Package

### Build VSIX Package
```bash
npm install -g vsce
vsce package
```

This creates `env-watcher-[version].vsix` file.

## Release Process

### 1. VS Code Marketplace
- [ ] Go to [Publisher Management](https://marketplace.visualstudio.com/manage/publishers/debugsoul)
- [ ] Upload new `.vsix` file
- [ ] Update extension description if needed
- [ ] Publish release

### 2. GitHub Release
- [ ] Create new tag: `git tag v[version]`
- [ ] Push tag: `git push origin v[version]`
- [ ] Create GitHub release with changelog
- [ ] Attach `.vsix` file to release

### 3. Post-Release
- [ ] Test installation from marketplace
- [ ] Update any documentation links
- [ ] Announce on relevant channels

## Quick Commands
```bash
# Build package
vsce package

# Install locally for testing
code --install-extension env-watcher-[version].vsix
```