# Setup and Installation Guide

This guide provides step-by-step instructions to set up and run IntelliJ IDEA Community Edition on your Ubuntu/Linux machine.

## 📋 Table of Contents

1. [Prerequisites](#prerequisites)
2. [Clone the Repository](#clone-the-repository)
3. [Initial Configuration](#initial-configuration)
4. [Building the Project](#building-the-project)
5. [Running the IDE](#running-the-ide)
6. [Building Distribution](#building-distribution)
7. [Running Tests](#running-tests)
8. [Development Workflow](#development-workflow)
9. [Troubleshooting](#troubleshooting)

## Prerequisites

Before starting, ensure you have:

- ✅ Java 21 (JDK) installed
- ✅ Bazel 4.x or 5.x installed
- ✅ Git installed and configured
- ✅ At least 150 GB free disk space
- ✅ 16+ GB RAM (32 GB recommended)
- ✅ Completed the [Tools and Environment Setup](./TOOLS_AND_ENVIRONMENT.md)

Verify your setup:
```bash
java -version         # Should show Java 21
bazel --version       # Should show Bazel version
git --version         # Should show Git version
```

## Clone the Repository

### Step 1: Choose a Location

```bash
# Create a directory for development projects
mkdir -p ~/projects
cd ~/projects
```

### Step 2: Clone IntelliJ Community Fork

```bash
# Clone the repository (this will take a few minutes)
git clone https://github.com/JetBrains/intellij-community.git

# Or if you have a fork:
git clone https://github.com/YOUR_USERNAME/intellij-community.git

# Navigate into the directory
cd intellij-community
```

### Step 3: Verify Clone

```bash
# Check repository status
git status

# Should output:
# On branch master
# Your branch is up to date with 'origin/master'.
# nothing to commit, working tree clean
```

## Initial Configuration

### Step 1: Set Up Git Configuration

```bash
# Configure your Git user (if not already done globally)
git config user.name "Your Name"
git config user.email "your.email@example.com"

# Verify configuration
git config --list | grep user
```

### Step 2: Create Development Branch

```bash
# Create a branch for your development
git checkout -b feature/my-feature

# Or update from main
git fetch origin
git checkout -b feature/my-feature origin/master
```

### Step 3: Set Environment Variables

Add these to your `~/.bashrc` or `~/.bash_profile`:

```bash
# IntelliJ Community development environment
export INTELLIJ_HOME="$HOME/projects/intellij-community"
export JAVA_HOME="/usr/lib/jvm/java-21-openjdk-amd64"
export PATH="$JAVA_HOME/bin:$PATH"

# Bazel configuration
export BAZEL_CACHE_DIR="$HOME/.cache/bazel"

# Optional: Reduce build verbosity
export BAZEL_OPTS="--announce_rc"
```

Reload your shell:
```bash
source ~/.bashrc
# or for macOS
source ~/.zshrc
```

## Building the Project

### Option 1: Build Using installers.cmd (Recommended)

The `installers.cmd` script is the official build entry point:

```bash
# View available options
./installers.cmd --help

# Build the full IDE distribution
./installers.cmd

# Build with custom output directory
./installers.cmd --output-root=/path/to/output
```

**Expected Output**:
```
Building IntelliJ IDEA Community Edition...
[Info] Bazel build started
[Progress] Compiling Java files...
[Progress] Compiling Kotlin files...
[Progress] Building plugins...
[Completed] Build successful
```

### Option 2: Build Using Bazel Directly

```bash
# Build all targets
bazel build //...

# Build specific target (the IDE binary)
bazel build :main_run

# Build with specific configuration
bazel build -c opt //...  # Optimized build
bazel build -c dbg //...  # Debug build

# Run the IDE directly
bazel run :main_run
```

### Build Targets Explained

| Target | Purpose |
|--------|---------|
| `//...` | All targets in the project |
| `:main_run` | Executable IDE binary |
| `//platform/...` | Platform modules |
| `//java/...` | Java language support |
| `//plugins/...` | All plugins |

### Build Configuration Files

Important configuration files for building:

- **`BUILD.bazel`** - Root Bazel build definition
- **`MODULE.bazel`** - Bazel module configuration
- **`common.bazelrc`** - Common Bazel settings
- **`installers.cmd`** - Official build script
- **`build/src/OpenSourceCommunityInstallersBuildTarget.kt`** - Build target definition

### Incremental Builds

For faster development, Bazel supports incremental builds:

```bash
# Bazel caches results and only rebuilds changed targets
bazel build :main_run

# Second build will be much faster
bazel build :main_run

# To force a clean build
bazel clean --expunge
bazel build :main_run
```

## Running the IDE

### Option 1: Run via Bazel (Easiest)

```bash
# Build and run in one command
bazel run :main_run

# The IDE window should open after ~30-60 seconds
```

### Option 2: Run Built JAR

After building with `installers.cmd`:

```bash
# Find the built JAR
find out/idea-ce/artifacts -name "*.jar" -type f

# Run it
java -jar out/idea-ce/artifacts/idea-community-*.jar
```

### Option 3: Run with Custom Configuration

Create a shell script for development runs with specific settings:

```bash
#!/bin/bash
# run-ide.sh

JAVA_HOME="/usr/lib/jvm/java-21-openjdk-amd64"
IDE_PROPS="-Didea.home.path=$(pwd)"
IDE_PROPS="$IDE_PROPS -Didea.config.path=$(pwd)/config/idea"
IDE_PROPS="$IDE_PROPS -Didea.system.path=$(pwd)/system/idea"
IDE_PROPS="$IDE_PROPS -Xmx2g"
IDE_PROPS="$IDE_PROPS -XX:+AllowEnhancedClassRedefinition"

bazel run :main_run -- $IDE_PROPS
```

### IDE Startup

When the IDE starts:

1. **Initial Load** (30-60 seconds): Bazel compiles and stages the IDE
2. **Plugin Loading**: IDE loads platform plugins and language support
3. **Indexing**: Initial code indexing occurs (may take a few minutes)
4. **Ready**: IDE window fully interactive

## Building Distribution

To create a distributable package:

```bash
# Build the distribution archive
./installers.cmd

# This creates:
# out/idea-ce/artifacts/idea-community-*.tar.gz  (Linux)
# out/idea-ce/artifacts/idea-community-*.zip     (Windows)
# out/idea-ce/artifacts/idea-community-*.dmg     (macOS)

# The archive can be distributed to other systems
```

## Running Tests

### Run All Tests

```bash
# Run the complete test suite (takes 30+ minutes)
./tests.cmd

# Or with Bazel
bazel test //...
```

### Run Specific Tests

```bash
# Run platform tests
bazel test //platform/...

# Run Java module tests
bazel test //java/...

# Run a single test class
bazel test //platform/platform-tests:MyTestClass

# Run with verbose output
bazel test // --test_output=all
```

### Test Configuration

Important test-related files:

- **`tests.cmd`** - Official test runner script
- **`.bazelrc`** - Test execution settings
- **`common.bazelrc`** - Common test configuration

### Test Output

```bash
# View test results
bazel test //platform/... --test_summary=detailed

# See failed tests
bazel test //platform/... --test_output=errors
```

## Development Workflow

### Typical Day-to-Day Development

#### 1. Update Your Branch

```bash
# Fetch latest changes
git fetch origin

# Rebase on main
git rebase origin/master

# Or merge (if you prefer)
git merge origin/master
```

#### 2. Make Changes

```bash
# Edit files in your IDE or editor
# Changes are typically in:
# - platform/*/src/        (Platform code)
# - plugins/*/src/         (Plugin code)
# - java/*/src/            (Java support code)
```

#### 3. Build and Test

```bash
# Build affected modules
bazel build //platform/where-you-made-changes/...

# Run related tests
bazel test //platform/where-you-made-changes/...

# Run the IDE to test manually
bazel run :main_run
```

#### 4. Commit Changes

```bash
# View changes
git status
git diff

# Stage changes
git add .

# Commit with descriptive message
git commit -m "Brief description of changes

Longer explanation if needed. Explain why the change was made.
"
```

#### 5. Push Changes

```bash
# Push to your branch
git push origin feature/my-feature

# Or to your fork
git push -u origin feature/my-feature
```

### Development Best Practices

1. **Always test locally** before pushing
   ```bash
   bazel test //...  # Run tests
   bazel run :main_run  # Test in IDE
   ```

2. **Use feature branches**
   ```bash
   git checkout -b feature/descriptive-name
   ```

3. **Commit frequently** with clear messages
   ```bash
   git commit -m "Clear description of what changed"
   ```

4. **Keep branches updated**
   ```bash
   git fetch origin
   git rebase origin/master
   ```

5. **Run linters and formatters**
   ```bash
   # IntelliJ IDEA has built-in code formatter
   # Or use Bazel for consistency
   ```

## Troubleshooting

### Build Issues

#### Issue: "Bazel cache corruption"

```bash
# Clear Bazel cache and rebuild
bazel clean --expunge

# Rebuild
bazel build :main_run
```

#### Issue: "Out of memory during build"

```bash
# Increase JVM memory allocation
export _JAVA_OPTIONS="-Xmx12g"

# Or modify common.bazelrc:
# startup --host_jvm_args=-Xmx16g
```

#### Issue: "Build fails with 'file not found'"

```bash
# Update git submodules
git submodule update --init --recursive

# Or try fetching again
bazel fetch //...
bazel build //...
```

### Runtime Issues

#### Issue: "IDE window doesn't open"

```bash
# Check system logs
tail -f ~/.idea/system/idea.log

# Ensure JAVA_HOME is set correctly
echo $JAVA_HOME

# Try with verbose output
bazel run :main_run -- --help
```

#### Issue: "Plugin loading errors"

```bash
# Clear plugin cache
rm -rf ~/.config/JetBrains/IntelliJIdea*

# Restart IDE
bazel run :main_run
```

#### Issue: "Very slow IDE startup"

```bash
# Disable unnecessary plugins in IDE settings
# Or increase heap size:
bazel run :main_run -- -Xmx4g
```

### Project Configuration Issues

#### Issue: "Project not recognized"

```bash
# Reimport project in IDE
# File → Invalidate Caches / Restart → Invalidate and Restart

# Or regenerate Bazel build files
bazel query //...
bazel build //...
```

#### Issue: "Module dependencies not resolved"

```bash
# Update dependencies
bazel fetch //...

# Sync Bazel project in IDE
# Tools → Bazel → Sync
```

## Performance Optimization

### Build Speed Tips

1. **Use SSD** for faster I/O
2. **Increase RAM** to 32+ GB
3. **Use Bazel caching**:
   ```bash
   # Enable disk cache
   export BAZEL_CACHE_DIR=$HOME/.cache/bazel
   ```

4. **Parallel builds**:
   ```bash
   # Already configured in common.bazelrc
   # Uses --jobs=HOST_CPUS*2
   ```

5. **Limit test scope**:
   ```bash
   # Only test changed modules
   bazel test //platform/changed-module/...
   ```

### IDE Performance Tips

1. **Increase heap size**:
   ```bash
   # Add to IDE launch
   -Xmx4g -XX:+UseG1GC
   ```

2. **Disable unused plugins**:
   - Settings → Plugins → Disable unused

3. **Use lightweight editor** features:
   - Settings → Editor → General

4. **Index only essential**:
   - File → Invalidate Caches → Index

## Next Steps

1. ✅ Repository cloned and configured
2. 📦 Project built successfully
3. 🏗️ Read [Architecture Overview](./ARCHITECTURE_OVERVIEW.md)
4. 🚀 Start developing with [Adding New Features](./ADDING_NEW_FEATURES.md)

---

**Estimated Installation Time**: 1-3 hours (depends on internet speed and hardware)
**Expected Build Time**: 30-90 minutes (first build) / 5-10 minutes (incremental)
**Last Updated**: January 2026
