# IntelliJ IDEA Community Edition - Developer Guide

Welcome to the IntelliJ IDEA Community Edition Developer Guide! This comprehensive guide is designed to help developers of all experience levels understand the project structure, set up the development environment, and effectively contribute to the IntelliJ Platform.

## 📖 Table of Contents

1. [Quick Start](#quick-start)
2. [Before You Begin](#before-you-begin)
3. [Documentation Structure](#documentation-structure)
4. [Key Concepts](#key-concepts)
5. [Common Tasks](#common-tasks)
6. [Getting Help](#getting-help)

## Quick Start

For the fastest setup, follow these steps:

1. **Read the Environment Setup Guide**: [Tools and Environment Setup](./docs/TOOLS_AND_ENVIRONMENT.md)
2. **Install Prerequisites**: Ensure you have Bazel, Java 21, and Kotlin
3. **Clone and Configure**: Follow [Setup and Installation Guide](./docs/SETUP_AND_INSTALLATION.md)
4. **Build the Project**: Run `./installers.cmd` (Linux/Mac) or `installers.cmd` (Windows)
5. **Understand Architecture**: Review [Architecture Overview](./docs/ARCHITECTURE_OVERVIEW.md)
6. **Start Contributing**: See [Adding New Features](./docs/ADDING_NEW_FEATURES.md)

## Before You Begin

### What is IntelliJ IDEA Community Edition?

IntelliJ IDEA Community Edition is an open-source IDE (Integrated Development Environment) built on the IntelliJ Platform. It includes:

- **Advanced Code Editor** with syntax highlighting, code completion, and refactoring
- **Project Management** with flexible project/module structure
- **Version Control Integration** (Git, Mercurial, etc.)
- **Build System Support** (Gradle, Maven, Ant)
- **Debugger** for Java, Kotlin, and other languages
- **Testing Framework** integration (JUnit, TestNG, etc.)
- **Language Support** for Java, Kotlin, Python, and more
- **Plugin Architecture** for extending functionality

### Key Technologies

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Language** | Java & Kotlin | ~163K source files, modern JVM language support |
| **Build System** | Bazel | Primary build system with legacy Ant support |
| **UI Framework** | Swing | Desktop GUI framework |
| **Database** | SQLite | For VCS logs, indexing, and metadata |
| **Runtime** | JetBrains Runtime 21 | Custom JDK 21 distribution |
| **Module System** | IntelliJ Plugin Framework | Extensible plugin architecture |

## Documentation Structure

This guide is organized into specialized documents for different aspects of development:

### 📚 Core Documentation

| Document | Purpose | Audience |
|----------|---------|----------|
| [Setup and Installation Guide](./docs/SETUP_AND_INSTALLATION.md) | Step-by-step setup for Ubuntu/Linux | All developers |
| [Tools and Environment Setup](./docs/TOOLS_AND_ENVIRONMENT.md) | Required tools and their installation | All developers |
| [Architecture Overview](./docs/ARCHITECTURE_OVERVIEW.md) | Project structure and design patterns | Feature developers |
| [Database Configuration](./docs/DATABASE_CONFIGURATION.md) | SQLite setup and persistence layer | Backend developers |
| [Adding New Features](./docs/ADDING_NEW_FEATURES.md) | Guidelines for implementing features | All developers |

## Key Concepts

### 1. Project Structure

```
intellij-community/
├── platform/              # Core IDE framework (161 modules)
│   ├── platform-api/
│   ├── platform-impl/
│   ├── editor/
│   ├── lang-api/ & lang-impl/
│   ├── vcs-api/ & vcs-impl/
│   ├── indexing-api/ & indexing-impl/
│   └── ...
├── plugins/               # Language support & features (90+ plugins)
│   ├── java/
│   ├── kotlin/
│   ├── python/
│   ├── gradle/
│   ├── maven/
│   └── ...
├── java/                  # Java IDE support (49 modules)
├── python/                # Python IDE support
├── build/                 # Build scripts
└── docs/                  # This developer guide
```

### 2. Module Organization

The project follows a **modular architecture** with clear separation:

- **`*-api`** modules define public interfaces and contracts
- **`*-impl`** modules contain implementation details
- **Plugins** extend core functionality through a plugin framework
- **Dependencies** flow downward (impl depends on api, but never vice versa)

### 3. Extension Points

IntelliJ Platform provides **extension points** for plugins to hook into the IDE:

```kotlin
// Example: Register a custom action
<extensions defaultExtensionNs="com.intellij">
  <action id="MyAction" class="com.example.MyAction" text="My Action"/>
</extensions>
```

### 4. Persistence Layer

The project uses **SQLite** for storing:

- VCS log history
- Code index data
- Search indices
- Project metadata

See [Database Configuration](./docs/DATABASE_CONFIGURATION.md) for details.

## Common Tasks

### For New Developers

1. **Setting up development environment**: See [Setup and Installation](./docs/SETUP_AND_INSTALLATION.md)
2. **Understanding project structure**: See [Architecture Overview](./docs/ARCHITECTURE_OVERVIEW.md)
3. **Running the IDE locally**: Follow [Setup and Installation](./docs/SETUP_AND_INSTALLATION.md)

### For Feature Developers

1. **Adding a new language support**: See [Architecture Overview](./docs/ARCHITECTURE_OVERVIEW.md) → Language Support
2. **Creating a new plugin**: See [Adding New Features](./docs/ADDING_NEW_FEATURES.md) → Plugin Development
3. **Extending IDE functionality**: See [Adding New Features](./docs/ADDING_NEW_FEATURES.md) → Extension Points

### For Backend Developers

1. **Working with VCS data**: See [Database Configuration](./docs/DATABASE_CONFIGURATION.md)
2. **Implementing indexing**: See [Architecture Overview](./docs/ARCHITECTURE_OVERVIEW.md) → Indexing
3. **Building on the platform**: See [Architecture Overview](./docs/ARCHITECTURE_OVERVIEW.md) → Core Architecture

## Development Workflow

### Building the Project

```bash
# Using installers.cmd (recommended)
./installers.cmd --help                    # See build options
./installers.cmd                           # Build full distribution

# Using Bazel directly
bazel build //...                          # Build all targets
bazel build :main_run                      # Build IDE to run
bazel test //...                           # Run all tests
```

### Running the IDE

```bash
# Option 1: Via Bazel (recommended)
bazel run :main_run

# Option 2: Via jar file (after building)
java -jar out/idea-ce/artifacts/idea-community-*.jar
```

### Testing

```bash
# Run all tests
bazel test //...

# Run specific test module
bazel test //platform/platform-tests/...

# Run with verbose output
bazel test // --test_output=all
```

## Getting Help

### Within This Guide

- Use the **Table of Contents** at the top of each document
- Search for specific topics using your editor's find function (Ctrl+F / Cmd+F)
- Check the **Quick Start** sections in each guide

### External Resources

- **Official Documentation**: https://plugins.jetbrains.com/docs/intellij/
- **GitHub Issues**: https://github.com/JetBrains/intellij-community/issues
- **Community Forums**: https://intellij-support.jetbrains.com/
- **Plugin Development**: https://plugins.jetbrains.com/docs/intellij/plugin-development.html

### Common Issues

- **Build fails**: Check [Setup and Installation](./docs/SETUP_AND_INSTALLATION.md) → Troubleshooting
- **Environment issues**: See [Tools and Environment Setup](./docs/TOOLS_AND_ENVIRONMENT.md) → Troubleshooting
- **Module not found**: Review [Architecture Overview](./docs/ARCHITECTURE_OVERVIEW.md) → Module Dependencies

## Project Statistics

- **~163,000 source files** (Java + Kotlin)
- **161 platform modules** + **90+ plugins**
- **Java 21** compilation and runtime
- **Bazel** build system with hermetic testing
- **SQLite** for persistence
- **Swing** for desktop UI

## Next Steps

1. ✅ Read this introduction
2. 📦 Visit [Tools and Environment Setup](./docs/TOOLS_AND_ENVIRONMENT.md)
3. 🛠️ Follow [Setup and Installation](./docs/SETUP_AND_INSTALLATION.md)
4. 🏗️ Study [Architecture Overview](./docs/ARCHITECTURE_OVERVIEW.md)
5. 🚀 Start with [Adding New Features](./docs/ADDING_NEW_FEATURES.md)

---

**Last Updated**: January 2026
**Version**: 1.0
**Status**: Community Edition (Open Source)

For feedback or suggestions on this guide, please open an issue or discussion on the project repository.
