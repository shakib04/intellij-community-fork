# Architecture Overview

This guide explains the architecture and design of IntelliJ IDEA Community Edition, helping you understand how to develop new features and navigate the codebase.

## 📋 Table of Contents

1. [High-Level Architecture](#high-level-architecture)
2. [Core Components](#core-components)
3. [Module Organization](#module-organization)
4. [Plugin Architecture](#plugin-architecture)
5. [Data Flow](#data-flow)
6. [Extension Points](#extension-points)
7. [Key Design Patterns](#key-design-patterns)
8. [Adding Features](#adding-features)

## High-Level Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                   IntelliJ IDEA IDE                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │             User Interface (Swing)                   │   │
│  │  ├─ Editor Panel        ├─ Tool Windows           │   │
│  │  ├─ Project Explorer    ├─ Status Bar             │   │
│  │  └─ Main Menu           └─ Dialogs/Wizards        │   │
│  └──────────────────────────────────────────────────────┘   │
│                           ↓                                  │
│  ┌──────────────────────────────────────────────────────┐   │
│  │        IntelliJ Platform (Core Framework)            │   │
│  │  ├─ Application            ├─ Project Model        │   │
│  │  ├─ Event System           ├─ File System          │   │
│  │  ├─ Extension Points       ├─ PSI (Code Model)     │   │
│  │  ├─ Action System          ├─ Refactoring Engine   │   │
│  │  ├─ Virtual File System    └─ Configuration Store  │   │
│  └──────────────────────────────────────────────────────┘   │
│                           ↓                                  │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           Language Support Modules                   │   │
│  │  ├─ Java              ├─ Kotlin                   │   │
│  │  ├─ Python            ├─ Gradle/Maven             │   │
│  │  └─ VCS Integration   └─ Debugger Framework      │   │
│  └──────────────────────────────────────────────────────┘   │
│                           ↓                                  │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Persistence & Storage                    │   │
│  │  ├─ SQLite Database   ├─ File Cache              │   │
│  │  ├─ Configuration     └─ Index Storage           │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Application Layer

**Location**: `platform/platform-impl/src/com/intellij/openapi/application/`

**Responsibility**: Manages the IDE application lifecycle

```kotlin
// Core classes
ApplicationImpl              // Main application instance
ApplicationManager          // Singleton accessor
Application interface       // Public API
```

**Key Features**:
- Application startup and shutdown
- Thread-safe access to application instance
- Event dispatch and message routing
- Coroutine context for async operations

### 2. Project Model

**Location**: `platform/projectModel-impl/src/com/intellij/openapi/project/`

**Responsibility**: Represents the project structure and metadata

```
Project
├── Modules
│   ├── Sources
│   ├── Dependencies
│   └── Facets
├── VFS (Virtual File System)
├── Content Roots
└── SDK/Libraries
```

**Key Classes**:
```kotlin
Project                     // Project interface
ProjectManager              // Create/open/close projects
Module                      // Module within project
ModuleManager               // Manage modules
```

### 3. Virtual File System (VFS)

**Location**: `platform/platform-api/src/com/intellij/openapi/vfs/`

**Responsibility**: Abstract file system with caching and notifications

**Benefits**:
- File change notifications
- Automatic refresh of changes from disk
- Change batching for performance
- Cross-platform file handling

```kotlin
VirtualFile                 // File abstraction
VirtualFileManager          // File system operations
LocalFileSystem             // Physical file system
VfsUtil                     // Utility methods
```

### 4. PSI (Program Structure Interface)

**Location**: `platform/lang-api/src/com/intellij/psi/`

**Responsibility**: Abstract syntax tree and code model

**What it does**:
- Parses source code into AST
- Provides code analysis API
- Caches parsing results
- Supports language-specific implementations

```kotlin
PsiFile                     // Represents a source file
PsiElement                  // Base class for AST nodes
PsiClass, PsiMethod, ...    // Language-specific elements
PsiManager                  // Manage PSI files
```

### 5. Action System

**Location**: `platform/platform-api/src/com/intellij/openapi/actionSystem/`

**Responsibility**: Handles menu items, toolbar buttons, keyboard shortcuts

**How it works**:
1. Action is registered in `plugin.xml`
2. Action class implements `AnAction`
3. IDE calls `actionPerformed()` when triggered

```kotlin
AnAction                    // Base action class
ActionManager               // Register/invoke actions
KeyboardShortcut            // Keyboard binding
```

### 6. Editor

**Location**: `platform/editor/src/com/intellij/openapi/editor/`

**Responsibility**: Text editing component with syntax highlighting

**Features**:
- Syntax highlighting
- Code completion
- Error annotations
- Folding and navigation
- Undo/redo

```kotlin
Editor                      // Editor instance
EditorFactory               // Create editors
EditorSettings              // Editor preferences
```

### 7. Indexing and Code Analysis

**Location**: `platform/indexing-impl/src/com/intellij/psi/stubs/`

**Responsibility**: Indexes code for fast searches and analysis

**What it indexes**:
- Class/method definitions
- File references
- Symbols and identifiers
- Custom indices

```kotlin
StubIndex                   // Stub-based indices
FileBasedIndex              // File-based indices
IndexableFileSet            // Files to index
```

### 8. VCS Integration

**Location**: `platform/vcs-api/src/com/intellij/openapi/vcs/`

**Responsibility**: Version control system support

**Supports**:
- Git, Mercurial, Subversion, etc.
- Change tracking
- Commit workflow
- Blame and history

```kotlin
VcsManager                  // VCS operations
AbstractVcs                 // VCS implementation base
VcsRoot                     // VCS configuration
```

## Module Organization

### Directory Structure

```
intellij-community/
├── platform/               # Core platform (161 modules)
│   ├── platform-api/       # Public API
│   ├── platform-impl/      # Implementation
│   ├── core-api/
│   ├── core-impl/
│   ├── editor/
│   ├── editor-ui-api/
│   ├── editor-ui-ex/
│   ├── lang-api/
│   ├── lang-impl/
│   ├── vcs-api/
│   ├── vcs-impl/
│   ├── vcs-log-impl/
│   ├── indexing-api/
│   ├── indexing-impl/
│   ├── xdebugger-api/
│   ├── xdebugger-impl/
│   ├── execution/
│   ├── execution-impl/
│   ├── projectModel-api/
│   ├── projectModel-impl/
│   ├── analysis-api/
│   ├── analysis-impl/
│   ├── sqlite/
│   ├── configuration-store-impl/
│   ├── util/
│   └── ... (many more)
│
├── plugins/                # Optional plugins (90+)
│   ├── git4idea/           # Git support
│   ├── github/             # GitHub integration
│   ├── gradle/             # Gradle support
│   ├── maven/              # Maven support
│   ├── java-decompiler/    # Bytecode decompiler
│   ├── junit/              # JUnit runner
│   ├── testng/             # TestNG runner
│   ├── kotlin/             # Kotlin support
│   ├── groovy/             # Groovy support
│   └── ... (80+ more)
│
├── java/                   # Java IDE support (49 modules)
│   ├── java-psi-api/
│   ├── java-psi-impl/
│   ├── java-analysis-api/
│   ├── java-analysis-impl/
│   ├── java-impl/
│   ├── compiler/
│   ├── debugger/
│   └── ...
│
├── python/                 # Python IDE support
│
├── build/                  # Build system files
│   ├── src/
│   └── scripts/
│
└── docs/                   # This developer guide
```

### Dependency Flow

Dependencies in IntelliJ follow a strict downward flow:

```
      util
        ↑
    platform-api
        ↑
   platform-impl
        ↑
    lang-api / lang-impl
        ↑
  language-specific modules (java/, kotlin/, etc.)
```

**Key Rule**:
- `*-api` modules depend only on `platform-api`, `util`, and other `*-api` modules
- `*-impl` modules depend on their own `*-api` module
- Higher-level modules depend on lower-level modules, NEVER vice versa

## Plugin Architecture

### Plugin Basics

Plugins extend IntelliJ using extension points. No direct modification of core code needed!

### Plugin Structure

```
my-plugin/
├── src/
│   └── com/example/myplugin/
│       ├── actions/
│       ├── inspections/
│       └── extensions/
├── resources/
│   └── META-INF/
│       └── plugin.xml          # Plugin descriptor
└── build.xml or build.gradle   # Build configuration
```

### plugin.xml Example

```xml
<idea-plugin>
  <id>com.example.myplugin</id>
  <name>My Plugin</name>
  <version>1.0</version>

  <extensions defaultExtensionNs="com.intellij">
    <!-- Register action -->
    <action id="MyAction" class="com.example.myplugin.actions.MyAction"
            text="My Action" description="Description">
      <keyboard-shortcut keymap="$default" first-keystroke="ctrl alt M"/>
    </action>

    <!-- Register inspection -->
    <localInspection language="JAVA" shortName="MyInspection"
                     displayName="My Inspection"
                     groupName="Java"
                     implementationClass="com.example.myplugin.inspections.MyInspection"
                     enabledByDefault="true" level="WARNING"/>
  </extensions>
</idea-plugin>
```

### Extension Point Registration

Common extension points:

| Extension Point | Purpose | Example |
|-----------------|---------|---------|
| `<action>` | Menu/toolbar actions | Custom refactoring |
| `<localInspection>` | Code inspections | Custom lint rule |
| `<projectService>` | Service per project | Cache/state management |
| `<applicationService>` | Application-wide service | Global configuration |
| `<runConfigurationType>` | Run configuration | Custom runner |
| `<debugger>` | Debugger support | Language debugger |
| `<fileType>` | Custom file type | New language |
| `<lang.syntaxHighlighter>` | Syntax highlighting | Color syntax |

## Data Flow

### Typical Feature Interaction

```
User Action (Click button, type code, etc.)
    ↓
Event System dispatches event
    ↓
Action/Handler processes event
    ↓
Access Project/Module/VirtualFile
    ↓
Access PSI (code model)
    ↓
Analyze code, modify files
    ↓
Update UI (editor, inspections, etc.)
    ↓
Persist changes (save to disk)
    ↓
Update indices
```

### Example: Code Completion

```
User types: "myObj.|"
    ↓
EditorActionHandler triggered
    ↓
CodeCompletionManager starts completion
    ↓
PSI analyzes "myObj" type
    ↓
Index searches matching members
    ↓
Completion contributors add suggestions
    ↓
Renderer displays popup
    ↓
User selects → Insert into editor
```

## Extension Points

### Custom Action Example

```kotlin
// File: src/com/example/MyAction.kt
import com.intellij.openapi.actionSystem.AnAction
import com.intellij.openapi.actionSystem.AnActionEvent

class MyAction : AnAction() {
    override fun actionPerformed(e: AnActionEvent) {
        val project = e.project ?: return
        // Your action logic here
    }

    override fun update(e: AnActionEvent) {
        // Enable/disable action based on context
        e.presentation.isEnabled = e.project != null
    }
}
```

### Custom Inspection Example

```kotlin
// File: src/com/example/MyInspection.kt
import com.intellij.codeInspection.LocalInspectionTool
import com.intellij.codeInspection.ProblemsHolder
import com.intellij.psi.PsiElementVisitor

class MyInspection : LocalInspectionTool() {
    override fun buildVisitor(holder: ProblemsHolder, isOnTheFly: Boolean): PsiElementVisitor {
        return object : PsiElementVisitor() {
            override fun visitElement(element: PsiElement) {
                // Check element and report problems
                if (isProblem(element)) {
                    holder.registerProblem(element, "Problem message")
                }
            }
        }
    }
}
```

## Key Design Patterns

### 1. Service Pattern

Services are singletons providing functionality:

```kotlin
// Get service
val service = project.getService(MyService::class.java)

// Or for application-wide
val appService = ApplicationManager.getApplication()
    .getService(MyAppService::class.java)
```

### 2. Listener Pattern

React to IDE events:

```kotlin
val connection = project.messageBus.connect()
connection.subscribe(VirtualFileManager.VFS_CHANGES) { event ->
    // Handle file changes
}
```

### 3. Visitor Pattern

Traverse PSI trees:

```kotlin
element.acceptChildren(object : PsiElementVisitor() {
    override fun visitElement(element: PsiElement) {
        // Process each element
    }
})
```

### 4. Factory Pattern

Create IDE components:

```kotlin
val editor = EditorFactory.getInstance().createEditor(document)
val project = ProjectManager.getInstance().createProject(...)
```

### 5. Async/Coroutine Pattern

Perform long operations without blocking UI:

```kotlin
val backgroundTask = launch(Dispatchers.Default) {
    // Long operation
    val result = computeHeavily()

    // Update UI
    invokeOnEDispatcher {
        updateUI(result)
    }
}
```

## Adding Features

### Step 1: Identify the Right Module

**For Java features**: `java/` or `plugins/java-decompiler/`

**For language features**: `plugins/kotlin/`, `plugins/groovy/`, etc.

**For platform features**: `platform/lang-impl/`, `platform/platform-impl/`

**For VCS features**: `platform/vcs-impl/`

### Step 2: Find Relevant Extension Points

Look in `plugin.xml` of similar modules:

```bash
# Find extension points
grep -r "localInspection" plugins/*/resources/META-INF/plugin.xml
```

### Step 3: Create Your Implementation

1. Create class extending appropriate base class
2. Implement required methods
3. Register in `plugin.xml` or programmatically
4. Add tests

### Step 4: Hook Into the Right Place

```kotlin
// Example: Hook into project opening
class MyProjectListener : ProjectManagerListener {
    override fun projectOpened(project: Project) {
        // Initialize when project opens
    }
}
```

## Testing Architecture

### Test Structure

```
module/
├── src/                    # Main code
├── tests/                  # Test code
│   └── com/example/
│       └── MyTest.java
└── resources/
    └── testData/           # Test fixtures
```

### Running Tests

```bash
# Test specific module
bazel test //platform/platform-impl/...

# Test with output
bazel test //... --test_output=all
```

## Next Steps

1. ✅ Understand the overall architecture
2. 📚 Read about specific components you'll work with
3. 📝 Review [Adding New Features](./ADDING_NEW_FEATURES.md)
4. 💻 Start implementing your feature

---

**Key Takeaway**: IntelliJ is a highly modular, plugin-based architecture. Most features are added through extension points, not core modifications.

**Last Updated**: January 2026
