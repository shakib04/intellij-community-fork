# Adding New Features to IntelliJ IDEA

This guide provides step-by-step instructions for implementing and contributing new features to IntelliJ IDEA Community Edition.

## 📋 Table of Contents

1. [Feature Development Workflow](#feature-development-workflow)
2. [Project Structure for Features](#project-structure-for-features)
3. [Common Feature Types](#common-feature-types)
4. [Step-by-Step Implementation](#step-by-step-implementation)
5. [Testing Your Feature](#testing-your-feature)
6. [Code Review Checklist](#code-review-checklist)
7. [Examples](#examples)
8. [Common Pitfalls](#common-pitfalls)

## Feature Development Workflow

### Overview

```
1. Plan & Design
    ↓
2. Create Branch
    ↓
3. Implement Feature
    ↓
4. Write Tests
    ↓
5. Test Locally
    ↓
6. Code Review
    ↓
7. Merge to Main
```

### Detailed Workflow

#### Step 1: Plan & Design

Before coding, understand what you want to build:

1. **Define the problem**: What issue does this feature solve?
2. **Research existing code**: How do similar features work?
3. **Design the solution**: What classes/modules will you create/modify?
4. **Check extension points**: Can you extend existing functionality instead of modifying core?

**Questions to ask**:
- Can this be implemented as a plugin?
- Should this extend existing extension points?
- What modules will this depend on?
- Do existing tests cover similar functionality?

#### Step 2: Create Development Branch

```bash
# Update main branch
git fetch origin
git checkout master
git pull origin master

# Create feature branch
git checkout -b feature/my-new-feature
# Or use descriptive names
git checkout -b bugfix/issue-12345
git checkout -b docs/update-readme
```

#### Step 3: Implement Feature

```bash
# Build frequently to catch errors early
bazel build //affected-module/...

# Test as you code
bazel test //affected-module/...

# Run IDE to test manually
bazel run :main_run
```

#### Step 4: Write Tests

```bash
# Create test files
# src/MyClass.kt
# tests/MyClassTest.kt

# Run tests
bazel test //module/...
```

#### Step 5: Test Locally

```bash
# Run the IDE
bazel run :main_run

# Test your feature manually
# - Try normal use cases
# - Try edge cases
# - Check performance
# - Verify error handling
```

#### Step 6: Code Review

```bash
# Push changes
git push -u origin feature/my-new-feature

# Create pull request on GitHub
# Link related issues
# Describe changes
# Include screenshots if UI change
```

#### Step 7: Merge

After review approval and CI passes:

```bash
# Update branch if needed
git fetch origin
git rebase origin/master

# All conflicts resolved, push
git push origin feature/my-new-feature

# Merge on GitHub or via command line
git merge --ff-only feature/my-new-feature
git push origin master
```

## Project Structure for Features

### Where to Add Code

| Feature Type | Location | Example |
|---|---|---|
| **Language Support** | `plugins/[language]/` | `plugins/kotlin/` |
| **Build Tool Support** | `plugins/[tool]/` | `plugins/gradle/` |
| **VCS Support** | `plugins/[vcs]/` | `plugins/git4idea/` |
| **Core Platform Feature** | `platform/[category]/` | `platform/lang-impl/` |
| **Inspection/Analysis** | `plugins/inspections/` or plugin | `platform/analysis-impl/` |
| **Refactoring** | Language module | `java/refactoring/` |
| **Debugger** | `platform/xdebugger-impl/` or plugin | `java/debugger/` |
| **Custom Plugin** | `plugins/[your-plugin]/` | `plugins/my-feature/` |

### Creating a New Module

```
new-feature-module/
├── src/
│   └── com/intellij/newfeature/
│       ├── MyComponent.kt
│       ├── MyAction.kt
│       └── MyInspection.kt
├── tests/
│   └── com/intellij/newfeature/
│       └── MyComponentTest.kt
├── resources/
│   └── META-INF/
│       └── plugin.xml
└── BUILD.bazel
```

## Common Feature Types

### 1. Custom Action (Menu Item / Toolbar Button)

**Use Case**: Add a new menu item or toolbar button that performs an action

**Implementation Steps**:

1. **Create Action Class**:
```kotlin
// File: my-plugin/src/com/example/MyAction.kt
import com.intellij.openapi.actionSystem.AnAction
import com.intellij.openapi.actionSystem.AnActionEvent
import com.intellij.openapi.ui.Messages

class MyAction : AnAction() {
    override fun actionPerformed(e: AnActionEvent) {
        val project = e.project ?: return
        val editor = e.getData(CommonDataKeys.EDITOR) ?: return

        // Your action logic
        Messages.showInfoMessage(project, "Action executed!", "Info")
    }

    override fun update(e: AnActionEvent) {
        // Enable/disable based on context
        val editor = e.getData(CommonDataKeys.EDITOR)
        e.presentation.isEnabled = editor != null && e.project != null
    }
}
```

2. **Register in plugin.xml**:
```xml
<idea-plugin>
  <extensions defaultExtensionNs="com.intellij">
    <action id="MyPlugin.MyAction"
            class="com.example.MyAction"
            text="My Action"
            description="Performs my custom action">
      <add-to-group group-id="EditMenu" anchor="last"/>
      <keyboard-shortcut keymap="$default" first-keystroke="ctrl alt M"/>
    </action>
  </extensions>
</idea-plugin>
```

3. **Test the Action**:
```bash
bazel run :main_run

# In IDE:
# Edit menu → My Action
# Or press Ctrl+Alt+M
```

### 2. Code Inspection

**Use Case**: Add a code quality check that warns developers

**Implementation Steps**:

1. **Create Inspection Class**:
```kotlin
// File: my-plugin/src/com/example/MyInspection.kt
import com.intellij.codeInspection.LocalInspectionTool
import com.intellij.codeInspection.ProblemsHolder
import com.intellij.psi.JavaElementVisitor
import com.intellij.psi.PsiClass
import com.intellij.psi.PsiElementVisitor

class AvoidLongClassNameInspection : LocalInspectionTool() {
    private val MAX_CLASS_NAME_LENGTH = 50

    override fun buildVisitor(
        holder: ProblemsHolder,
        isOnTheFly: Boolean
    ): PsiElementVisitor {
        return object : JavaElementVisitor() {
            override fun visitClass(aClass: PsiClass) {
                super.visitClass(aClass)

                if (aClass.name != null && aClass.name!!.length > MAX_CLASS_NAME_LENGTH) {
                    holder.registerProblem(
                        aClass.nameIdentifier ?: return,
                        "Class name '${aClass.name}' is too long",
                        ProblemHighlightType.WEAK_WARNING,
                        LocalQuickFixBase("Rename class") {
                            // Quick fix implementation
                        }
                    )
                }
            }
        }
    }
}
```

2. **Register in plugin.xml**:
```xml
<extensions defaultExtensionNs="com.intellij">
  <localInspection
      language="JAVA"
      shortName="AvoidLongClassName"
      displayName="Avoid Long Class Names"
      groupName="Java"
      enabledByDefault="true"
      level="WARNING"
      implementationClass="com.example.AvoidLongClassNameInspection"/>
</extensions>
```

3. **Test the Inspection**:
```bash
# Create test file
cat > /tmp/test.java << 'EOF'
public class VeryVeryVeryVeryVeryVeryVeryVeryVeryVeryLongClassNameThatExceedsLimit {
}
EOF

# Open in IDE and see warning
```

### 3. Refactoring

**Use Case**: Add automatic code transformation (rename, extract, etc.)

**Implementation Steps**:

1. **Create Refactoring Handler**:
```kotlin
// File: my-plugin/src/com/example/MyRefactoring.kt
import com.intellij.lang.refactoring.RefactoringSupportProvider
import com.intellij.psi.PsiElement

class MyRefactoringSupportProvider : RefactoringSupportProvider() {
    override fun isSafeDeleteAvailable(element: PsiElement): Boolean {
        // Check if element can be safely deleted
        return element is PsiClass
    }

    override fun isInlineAvailable(element: PsiElement): Boolean {
        // Check if element can be inlined
        return element is PsiMethod
    }
}
```

2. **Register Provider**:
```xml
<extensions defaultExtensionNs="com.intellij">
  <lang.refactoringSupportProvider
      language="JAVA"
      implementationClass="com.example.MyRefactoringSupportProvider"/>
</extensions>
```

### 4. Code Completion Contributor

**Use Case**: Add custom suggestions to code completion

**Implementation Steps**:

1. **Create Completion Contributor**:
```kotlin
// File: my-plugin/src/com/example/MyCompletionContributor.kt
import com.intellij.codeInsight.completion.CompletionContributor
import com.intellij.codeInsight.completion.CompletionParameters
import com.intellij.codeInsight.completion.CompletionResultSet
import com.intellij.codeInsight.lookup.LookupElementBuilder

class MyCompletionContributor : CompletionContributor() {
    override fun fillCompletionVariants(
        parameters: CompletionParameters,
        result: CompletionResultSet
    ) {
        val position = parameters.position

        // Add custom completions
        result.addElement(
            LookupElementBuilder
                .create("myCustomKeyword")
                .withTypeText("Custom")
                .bold()
        )
    }
}
```

2. **Register Contributor**:
```xml
<extensions defaultExtensionNs="com.intellij">
  <completion.contributor
      language="JAVA"
      implementationClass="com.example.MyCompletionContributor"
      order="first"/>
</extensions>
```

## Step-by-Step Implementation

### Template: Adding a Simple Feature

#### 1. Create Module Structure

```bash
# Create directory
mkdir -p my-new-feature/{src,tests,resources/META-INF}

# Create basic directories
mkdir -p my-new-feature/src/com/intellij/mynewfeature
mkdir -p my-new-feature/tests/com/intellij/mynewfeature
```

#### 2. Create BUILD.bazel File

```python
# File: my-new-feature/BUILD.bazel
load("@rules_kotlin//kotlin:jvm.bzl", "kt_jvm_library", "kt_jvm_test")
load("@rules_java//java:defs.bzl", "java_library")

kt_jvm_library(
    name = "my-new-feature",
    srcs = glob(["src/**/*.kt"]),
    resources = glob(["resources/**"]),
    visibility = ["//visibility:public"],
    deps = [
        "//platform/platform-api:platform",
        "//platform/lang-api:lang",
    ],
)

kt_jvm_test(
    name = "my-new-feature-tests",
    srcs = glob(["tests/**/*.kt"]),
    deps = [
        ":my-new-feature",
        "//platform/testFramework:testFramework",
        "@maven//:junit_junit",
    ],
)
```

#### 3. Implement Core Class

```kotlin
// File: my-new-feature/src/com/intellij/mynewfeature/MyComponent.kt
import com.intellij.openapi.components.Service
import com.intellij.openapi.project.Project

@Service(Service.Level.PROJECT)
class MyComponent(private val project: Project) {

    fun doSomething() {
        // Implementation
    }

    companion object {
        fun getInstance(project: Project): MyComponent {
            return project.getService(MyComponent::class.java)
        }
    }
}
```

#### 4. Create Plugin Configuration

```xml
<!-- File: my-new-feature/resources/META-INF/plugin.xml -->
<idea-plugin>
  <id>com.example.mynewfeature</id>
  <name>My New Feature</name>
  <vendor>Your Organization</vendor>
  <version>1.0</version>

  <description>
    Description of what this plugin does.
  </description>

  <depends>com.intellij.modules.platform</depends>

  <extensions defaultExtensionNs="com.intellij">
    <!-- Register services, actions, inspections, etc. -->
  </extensions>
</idea-plugin>
```

#### 5. Write Tests

```kotlin
// File: my-new-feature/tests/com/intellij/mynewfeature/MyComponentTest.kt
import com.intellij.testFramework.fixtures.BasePlatformTestCase
import org.junit.Test

class MyComponentTest : BasePlatformTestCase() {

    @Test
    fun testDoSomething() {
        val component = MyComponent.getInstance(myFixture.project)
        component.doSomething()
        // Assert expected behavior
    }
}
```

#### 6. Build and Test

```bash
# Build the module
bazel build //my-new-feature:my-new-feature

# Run tests
bazel test //my-new-feature:my-new-feature-tests

# Run in IDE
bazel run :main_run
```

## Testing Your Feature

### Unit Tests

```kotlin
class MyFeatureTest : BasePlatformTestCase() {

    @Test
    fun testBasicFunctionality() {
        val feature = MyFeature()
        val result = feature.process("input")
        assertEquals("expected", result)
    }

    @Test
    fun testWithProject() {
        val project = myFixture.project
        val component = MyComponent.getInstance(project)
        assertNotNull(component)
    }
}
```

### Integration Tests

```kotlin
class MyFeatureIntegrationTest : BasePlatformTestCase() {

    @Test
    fun testWithPsiElements() {
        myFixture.configureByText("Test.java", """
            public class Test {
                public void test() {}
            }
        """)

        val psiFile = myFixture.file
        assertNotNull(psiFile)
        // Analyze PSI structure
    }
}
```

### Running Tests

```bash
# Run all tests
bazel test //my-module/...

# Run specific test class
bazel test //my-module:MyComponentTest

# Run with output
bazel test //my-module/... --test_output=all

# Run and keep failed test logs
bazel test //my-module/... --test_output=errors
```

## Code Review Checklist

Before submitting your code for review:

- ✅ Code follows project style guidelines
- ✅ All tests pass locally
- ✅ No new compiler warnings
- ✅ Plugin.xml is properly configured
- ✅ Documentation/comments added
- ✅ Performance impact analyzed
- ✅ No unused imports or variables
- ✅ Error handling implemented
- ✅ Feature works on all platforms (Linux, macOS, Windows)
- ✅ No hardcoded paths or locale-specific strings
- ✅ Proper use of extension points (not modifying core)
- ✅ Backwards compatibility maintained

## Examples

### Example 1: Simple Action

See [Custom Action](#1-custom-action-menu-item--toolbar-button) section above.

### Example 2: Code Inspection with Quick Fix

```kotlin
class NullableParameterNeverNullAnalysis : LocalInspectionTool() {

    override fun buildVisitor(holder: ProblemsHolder, isOnTheFly: Boolean): PsiElementVisitor {
        return object : JavaElementVisitor() {
            override fun visitParameter(parameter: PsiParameter) {
                super.visitParameter(parameter)

                val annotations = parameter.annotations
                if (annotations.any { it.qualifiedName == "org.jetbrains.annotations.Nullable" }) {
                    // Check if parameter is always used without null check
                    if (neverNullChecked(parameter)) {
                        holder.registerProblem(
                            parameter,
                            "Parameter marked @Nullable but never null checked",
                            ProblemHighlightType.WEAK_WARNING
                        )
                    }
                }
            }
        }
    }

    private fun neverNullChecked(parameter: PsiParameter): Boolean {
        // Implementation to check if parameter is ever null checked
        return true
    }
}
```

### Example 3: Project Service

```kotlin
@Service(Service.Level.PROJECT)
class MyProjectService(private val project: Project) {

    fun analyzeProject() {
        // Analyze project structure
        project.modules.forEach { module ->
            // Process each module
        }
    }
}

// Register in plugin.xml
<extensions>
  <projectService serviceImplementation="com.example.MyProjectService"/>
</extensions>

// Use it
val service = project.getService(MyProjectService::class.java)
```

## Common Pitfalls

### 1. Not Checking if Editor/Project is Null

```kotlin
// ❌ Wrong
override fun actionPerformed(e: AnActionEvent) {
    val editor = e.getData(CommonDataKeys.EDITOR)
    val text = editor.document.text  // Can be null!
}

// ✅ Correct
override fun actionPerformed(e: AnActionEvent) {
    val editor = e.getData(CommonDataKeys.EDITOR) ?: return
    val text = editor.document.text
}
```

### 2. Blocking the Event Dispatch Thread (EDT)

```kotlin
// ❌ Wrong - blocks UI
override fun actionPerformed(e: AnActionEvent) {
    val result = expensiveComputation()  // Takes 10 seconds!
    updateUI(result)
}

// ✅ Correct - use background thread
override fun actionPerformed(e: AnActionEvent) {
    val project = e.project ?: return
    ProgressManager.getInstance().runProcessWithProgressAsynchronously(
        object : Task.Backgroundable(project, "Processing...") {
            override fun run(indicator: ProgressIndicator) {
                val result = expensiveComputation()
                invokeLater {
                    updateUI(result)
                }
            }
        }, null
    )
}
```

### 3. Memory Leaks from Listeners

```kotlin
// ❌ Wrong - listener never unregistered
class MyComponent {
    init {
        project.messageBus.connect().subscribe(VirtualFileManager.VFS_CHANGES) { event ->
            // Handle changes
        }
    }
}

// ✅ Correct - automatic disconnect
class MyComponent {
    init {
        val connection = project.messageBus.connect(this)  // Auto-disconnected
        connection.subscribe(VirtualFileManager.VFS_CHANGES) { event ->
            // Handle changes
        }
    }

    override fun dispose() {
        // Automatic cleanup
    }
}
```

### 4. Not Testing Thread Safety

```kotlin
// ❌ Wrong - not thread-safe
class MyCache {
    private val cache = mutableMapOf<String, String>()

    fun get(key: String) = cache[key]
    fun put(key: String, value: String) {
        cache[key] = value
    }
}

// ✅ Correct - thread-safe
class MyCache {
    private val cache = Collections.synchronizedMap(mutableMapOf<String, String>())

    fun get(key: String) = cache[key]
    fun put(key: String, value: String) {
        cache[key] = value
    }
}
```

### 5. Hardcoded Strings

```kotlin
// ❌ Wrong - not localizable
return "Hello, user!"

// ✅ Correct - use message bundles
import com.intellij.BundleBase

return BundleBase.message("greeting.message")

// In messages.properties:
// greeting.message=Hello, user!
```

## Next Steps

1. ✅ Understand feature development process
2. 📚 Pick a feature type and review its section
3. 💻 Create your feature branch
4. 🔧 Implement your feature
5. 🧪 Write comprehensive tests
6. 📝 Create a pull request

---

**Key Principle**: Use extension points and services. Avoid modifying core platform code directly.

**Last Updated**: January 2026
