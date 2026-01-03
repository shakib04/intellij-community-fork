# Tools and Environment Setup Guide

This guide covers all the required tools, software, and environment configuration needed to develop and build IntelliJ IDEA Community Edition.

## 📋 Table of Contents

1. [System Requirements](#system-requirements)
2. [Required Tools](#required-tools)
3. [Installation Instructions](#installation-instructions)
4. [Recommended Tools](#recommended-tools)
5. [IDE Configuration](#ide-configuration)
6. [Verification](#verification)
7. [Troubleshooting](#troubleshooting)

## System Requirements

### Minimum Hardware

- **CPU**: Quad-core processor (8+ cores recommended)
- **RAM**: 16 GB (32 GB recommended for comfortable development)
- **Disk Space**: 150+ GB (SSD strongly recommended)
- **Network**: Stable internet connection for downloading dependencies

### Supported Operating Systems

| OS | Status | Notes |
|---|--------|-------|
| **Ubuntu 20.04+ (Linux)** | ✅ Primary | Fully tested, this guide focuses on this |
| **macOS 11+** | ✅ Supported | Similar setup to Linux |
| **Windows 10/11** | ✅ Supported | Uses `.cmd` scripts instead of `.sh` |
| **Other Linux** | ✅ Supported | Same as Ubuntu setup |

## Required Tools

### 1. Java Development Kit (JDK)

**Why**: IntelliJ IDEA is built in Java and requires JDK 21 to compile and run.

**Download**:
- **Option A (Recommended)**: JetBrains Runtime 21 (custom JDK)
  - Optimized for IntelliJ products
  - Includes necessary patches for IDE functionality

- **Option B**: OpenJDK 21
  - Standard open-source JDK
  - Works but may have minor compatibility issues

**Installation**:
```bash
# Check if Java is already installed
java -version

# Should output Java 21 or higher
```

### 2. Bazel Build System

**Why**: Primary build system for IntelliJ IDEA. Provides:
- Hermetic builds (isolated, reproducible)
- Incremental compilation
- Distributed build caching
- Parallel execution

**Version**: Bazel 4.x or 5.x (project-specific)

**Download**: https://bazel.build/install

### 3. Git Version Control

**Why**: Source code management and repository access.

**Version**: 2.30+

**Installation**:
```bash
# Ubuntu/Debian
sudo apt-get install git

# Verify installation
git --version
```

### 4. Kotlin Compiler

**Why**: IntelliJ IDEA uses Kotlin for many components. Bazel handles this automatically, but understanding Kotlin is helpful.

**Version**: Kotlin 1.9+

**Note**: Usually managed by Bazel, no separate installation needed for basic development.

### 5. Build Tools

**Ant**: Legacy build tool (being phased out)

**Maven** (Optional): For understanding build scripts

**Gradle** (Optional): For testing Gradle integration

## Installation Instructions

### For Ubuntu 20.04+ / Debian-based Linux

#### Step 1: Install Java 21

```bash
# Update package list
sudo apt-get update

# Install OpenJDK 21
sudo apt-get install openjdk-21-jdk-headless openjdk-21-jdk

# Verify installation
java -version
javac -version

# Set as default (if multiple Java versions installed)
sudo update-alternatives --config java
```

**Alternative - Install JetBrains Runtime 21**:

```bash
# Download and extract (replace with actual download link)
mkdir -p ~/jvm
cd ~/jvm
# Download JBR21 from https://github.com/JetBrains/JetBrainsRuntime/releases
tar -xzf jbr-21*.tar.gz

# Set JAVA_HOME
echo 'export JAVA_HOME=~/jvm/jbr-21' >> ~/.bashrc
source ~/.bashrc
```

#### Step 2: Install Bazel

```bash
# Method 1: Using apt (if available in your Ubuntu version)
sudo apt-get install bazel

# Method 2: Install from official repository (recommended)
# Add Bazel repository to apt
curl https://bazel.build/bazel-release.pub.gpg | sudo apt-key add -
echo "deb [arch=amd64] https://storage.googleapis.com/bazel-apt stable jdk1.8" | sudo tee /etc/apt/sources.list.d/bazel-list.list

# Update and install
sudo apt-get update
sudo apt-get install bazel

# Verify installation
bazel --version
```

#### Step 3: Install Git

```bash
sudo apt-get install git

# Configure Git (if not already configured)
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Verify installation
git --version
```

#### Step 4: Install Additional Build Tools

```bash
# Optional but useful
sudo apt-get install build-essential cmake

# For native code compilation (if working with native modules)
sudo apt-get install gcc g++ make
```

#### Step 5: Set Environment Variables

Add these to your `~/.bashrc` or `~/.bash_profile`:

```bash
# JAVA_HOME
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64

# Add to PATH
export PATH=$JAVA_HOME/bin:$PATH

# Bazel cache location
export XDG_CACHE_HOME=~/.cache

# Optional: IntelliJ build cache
export INTELLIJ_BUILD_CACHE=~/.cache/intellij-build
```

Reload your shell:
```bash
source ~/.bashrc
```

### For macOS

#### Step 1: Install Homebrew (if not installed)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

#### Step 2: Install Java 21

```bash
# Using Homebrew
brew install openjdk@21

# Set JAVA_HOME (add to ~/.zshrc)
export JAVA_HOME="/usr/local/opt/openjdk@21"
export PATH="$JAVA_HOME/bin:$PATH"
```

#### Step 3: Install Bazel

```bash
brew install bazel

# Verify
bazel --version
```

#### Step 4: Install Git

```bash
# Usually pre-installed on macOS, but can update
brew install git
```

### For Windows

#### Using Chocolatey (Recommended)

```powershell
# Install Chocolatey if not present: https://chocolatey.org/install

# Install Java 21
choco install openjdk21

# Install Bazel
choco install bazel

# Install Git
choco install git
```

#### Manual Installation

1. Download Java 21 from oracle.com or adoptopenjdk.net
2. Download Bazel from bazel.build/install/windows
3. Download Git from git-scm.com

## Recommended Tools

### 1. IntelliJ IDEA (Any Edition)

**Why**: Develop the IDE using the IDE itself. Meta!

**Installation**:
- Download from https://www.jetbrains.com/idea/
- Community Edition is free
- Ultimate Edition has additional features

**Benefits**:
- Direct feedback while developing
- Built-in Bazel plugin
- Code inspection and refactoring tools

### 2. Command Line Tools

Install these useful development utilities:

```bash
# Ubuntu
sudo apt-get install vim emacs nano   # Text editors
sudo apt-get install tmux screen       # Terminal multiplexers
sudo apt-get install htop              # Process monitor
sudo apt-get install curl wget         # Download tools
sudo apt-get install jq                # JSON processor
```

### 3. Debugging Tools

```bash
# Ubuntu
sudo apt-get install gdb               # GNU Debugger
sudo apt-get install strace            # System call tracer
sudo apt-get install ltrace            # Library call tracer
```

### 4. Documentation Tools

```bash
# Ubuntu
sudo apt-get install doxygen           # Code documentation
sudo apt-get install graphviz          # Diagram generation
```

## IDE Configuration

### Setting Up IntelliJ IDEA for Development

If using IntelliJ IDEA to develop IntelliJ IDEA:

1. **Import Project**:
   - Open IntelliJ IDEA
   - File → Open → Select the `intellij-community` directory
   - Wait for Bazel project sync

2. **Configure JDK**:
   - File → Project Structure → Project
   - Set Project SDK to JDK 21
   - Set Project language level to 21

3. **Bazel Plugin**:
   - Install Bazel plugin if not already installed
   - Settings → Plugins → Search "Bazel" → Install

4. **Run Configuration**:
   - Create a Run Configuration to execute the IDE
   - Run → Edit Configurations
   - Add new "Bazel" configuration
   - Set target to `:main_run`

### VS Code Configuration (Alternative)

If using VS Code:

1. **Install Extensions**:
   - Extension Pack for Java
   - Bazel extension
   - Kotlin language support

2. **Workspace Settings** (`.vscode/settings.json`):
```json
{
  "[java]": {
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
      "source.fixAll": true
    }
  },
  "java.configuration.runtimes": [
    {
      "name": "JavaSE-21",
      "path": "/usr/lib/jvm/java-21-openjdk-amd64"
    }
  ]
}
```

## Verification

After installation, verify all tools are properly configured:

```bash
#!/bin/bash
# verification-script.sh

echo "=== Verifying Development Environment ==="

echo "✓ Java:"
java -version

echo -e "\n✓ Javac:"
javac -version

echo -e "\n✓ Git:"
git --version

echo -e "\n✓ Bazel:"
bazel --version

echo -e "\n✓ JAVA_HOME:"
echo $JAVA_HOME

echo -e "\n=== Environment Verification Complete ==="
```

Run this script:
```bash
chmod +x verification-script.sh
./verification-script.sh
```

All commands should display version information without errors.

## Troubleshooting

### Issue: "java: command not found"

**Solution**:
```bash
# Check Java installation
which java

# If not found, install Java 21 following the installation steps above

# Verify JAVA_HOME is set
echo $JAVA_HOME

# If empty, add to ~/.bashrc:
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
source ~/.bashrc
```

### Issue: "bazel: command not found"

**Solution**:
```bash
# Reinstall Bazel
sudo apt-get remove bazel
sudo apt-get install bazel

# Verify
bazel --version

# If still not found, add to PATH in ~/.bashrc
export PATH="/usr/local/bin:$PATH"
```

### Issue: "Wrong Java version"

**Solution**:
```bash
# Check current Java version
java -version

# Need Java 21
# If using OpenJDK, ensure java-21 is selected
sudo update-alternatives --config java

# Select the option with java-21
```

### Issue: Bazel cache issues

**Solution**:
```bash
# Clear Bazel cache
bazel clean --expunge

# Re-run build
bazel build //...
```

### Issue: Out of memory during build

**Solution**:
```bash
# Increase JVM heap size in .bazelrc or common.bazelrc
# Add or modify:
startup --host_jvm_args=-Xmx16g

# Or set environment variable
export _JAVA_OPTIONS="-Xmx16g"
```

### Issue: Git credential issues

**Solution**:
```bash
# Cache Git credentials for 1 hour
git config --global credential.helper cache
git config --global credential.helper 'cache --timeout=3600'

# Or use SSH keys (recommended)
# Generate: ssh-keygen -t ed25519
# Add to GitHub: https://github.com/settings/keys
```

## Next Steps

Once you've completed the setup:

1. ✅ Verify all tools are installed
2. 📦 Follow [Setup and Installation Guide](./SETUP_AND_INSTALLATION.md)
3. 🏗️ Read [Architecture Overview](./ARCHITECTURE_OVERVIEW.md)
4. 🚀 Start with [Adding New Features](./ADDING_NEW_FEATURES.md)

---

**Estimated Setup Time**: 30-60 minutes
**Last Updated**: January 2026
