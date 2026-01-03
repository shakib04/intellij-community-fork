# Database Configuration and Persistence

This guide explains how IntelliJ IDEA handles data persistence, SQLite configuration, and the storage layer architecture.

## 📋 Table of Contents

1. [Overview](#overview)
2. [SQLite Integration](#sqlite-integration)
3. [Data Storage Architecture](#data-storage-architecture)
4. [Configuration Storage](#configuration-storage)
5. [VCS Log Database](#vcs-log-database)
6. [Code Indexing](#code-indexing)
7. [Custom Persistence](#custom-persistence)
8. [Troubleshooting](#troubleshooting)

## Overview

### Storage Strategy

IntelliJ IDEA uses a **hybrid storage approach**:

| Storage Method | Purpose | Location |
|---|---|---|
| **SQLite Database** | Structured data (VCS logs, indices) | `~/.cache/JetBrains/IntelliJIdea*/` |
| **XML Configuration** | Settings and preferences | `~/.config/JetBrains/IntelliJIdea*/` |
| **File System Cache** | Code indices, compilation results | `~/.cache/JetBrains/` |
| **Project Files** | Project metadata (.iml, .idea/) | Project directory |

### Why This Approach?

1. **Performance**: SQLite for fast queries on large datasets
2. **Persistence**: XML for human-readable configuration
3. **Flexibility**: File system for per-project settings
4. **Compatibility**: Multiple storage backends supported

## SQLite Integration

### Module Location

**Primary module**: `platform/sqlite/`

```
platform/sqlite/
├── src/
│   └── com/intellij/database/
│       ├── sqlite/
│       │   ├── SqliteDataSource.kt    # SQLite connection factory
│       │   ├── SqliteDialect.kt       # SQLite SQL dialect
│       │   └── SqliteVcsLogIndex.kt   # VCS log storage
│       └── index/
│           └── SqliteVcsLogStorageBackend.kt
└── resources/
    └── schema.sql                      # Database schema
```

### SQLite Configuration

#### Default Configuration

```properties
# SQLite in IntelliJ
# Location: ~/.cache/JetBrains/IntelliJIdea[version]/

database.dir=~/.cache/JetBrains/IntelliJIdea<version>/
sqlite.version=3.40.x  # Embedded SQLite version
isolation.level=SERIALIZABLE
max.connections=10
statement.cache.size=500
```

#### Environment Variables

```bash
# Set custom database directory
export IDEA_DATABASE_DIR=/custom/db/path

# Set SQLite memory limits
export SQLITE_TMPDIR=/tmp
export SQLITE_TEMP_STORE=MEMORY

# Enable SQLite debug logging
export IDEA_SQLITE_DEBUG=true
```

#### Programmatic Configuration

```kotlin
// File: platform/sqlite/src/com/intellij/database/sqlite/SqliteConfig.kt

object SqliteConfig {
    val databaseDir: Path = Paths.get(
        System.getProperty("idea.database.dir")
            ?: defaultCacheDir()
    )

    val maxConnections: Int =
        System.getProperty("sqlite.max.connections", "10").toInt()

    val statementCacheSize: Int =
        System.getProperty("sqlite.statement.cache", "500").toInt()
}
```

### Creating Database Tables

#### Schema Definition

```sql
-- File: platform/sqlite/resources/schema.sql

-- VCS Log Index
CREATE TABLE IF NOT EXISTS vcs_log_index (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    commit_hash TEXT NOT NULL UNIQUE,
    author TEXT NOT NULL,
    timestamp INTEGER NOT NULL,
    message TEXT,
    file_changes TEXT,
    created_at INTEGER DEFAULT (strftime('%s', 'now'))
);

CREATE INDEX idx_vcs_log_timestamp ON vcs_log_index(timestamp);
CREATE INDEX idx_vcs_log_author ON vcs_log_index(author);

-- Code Index
CREATE TABLE IF NOT EXISTS code_index (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    file_path TEXT NOT NULL,
    symbol_name TEXT NOT NULL,
    symbol_type TEXT,
    line_number INTEGER,
    is_definition INTEGER,
    created_at INTEGER DEFAULT (strftime('%s', 'now'))
);

CREATE UNIQUE INDEX idx_code_symbol ON code_index(file_path, symbol_name, line_number);
```

#### Creating Tables Programmatically

```kotlin
// File: platform/sqlite/src/com/intellij/database/sqlite/SchemaManager.kt

class SchemaManager(private val dataSource: DataSource) {

    fun initializeSchema() {
        dataSource.connection.use { conn ->
            val statement = conn.createStatement()
            statement.executeUpdate("""
                CREATE TABLE IF NOT EXISTS vcs_log_index (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    commit_hash TEXT NOT NULL UNIQUE,
                    author TEXT NOT NULL,
                    timestamp INTEGER NOT NULL,
                    message TEXT
                )
            """)
        }
    }

    fun checkTableExists(tableName: String): Boolean {
        dataSource.connection.use { conn ->
            val metadata = conn.metaData
            val resultSet = metadata.getTables(null, null, tableName, null)
            return resultSet.next()
        }
    }
}
```

### Executing Queries

```kotlin
// File: platform/sqlite/src/com/intellij/database/sqlite/VcsLogRepository.kt

class VcsLogRepository(private val dataSource: DataSource) {

    fun insertCommit(commit: GitCommit) {
        dataSource.connection.use { conn ->
            val statement = conn.prepareStatement(
                "INSERT INTO vcs_log_index (commit_hash, author, timestamp, message) " +
                "VALUES (?, ?, ?, ?)"
            )
            statement.apply {
                setString(1, commit.hash)
                setString(2, commit.author)
                setLong(3, commit.timestamp)
                setString(4, commit.message)
                executeUpdate()
            }
        }
    }

    fun getCommitsByAuthor(author: String): List<GitCommit> {
        val commits = mutableListOf<GitCommit>()
        dataSource.connection.use { conn ->
            val statement = conn.prepareStatement(
                "SELECT commit_hash, author, timestamp, message " +
                "FROM vcs_log_index WHERE author = ? ORDER BY timestamp DESC"
            )
            statement.setString(1, author)
            val resultSet = statement.executeQuery()

            while (resultSet.next()) {
                commits.add(GitCommit(
                    hash = resultSet.getString("commit_hash"),
                    author = resultSet.getString("author"),
                    timestamp = resultSet.getLong("timestamp"),
                    message = resultSet.getString("message")
                ))
            }
        }
        return commits
    }
}
```

## Data Storage Architecture

### Storage Layer

```
┌──────────────────────────────────┐
│   IDE Components (Features)       │
│  ├─ VCS Log                       │
│  ├─ Code Index                    │
│  ├─ Search Results                │
│  └─ Project Metadata              │
└──────────────┬───────────────────┘
               │
┌──────────────▼───────────────────┐
│   Repository Layer                │
│  ├─ VcsLogRepository              │
│  ├─ CodeIndexRepository           │
│  └─ ProjectMetadataRepository     │
└──────────────┬───────────────────┘
               │
┌──────────────▼───────────────────┐
│   Data Access Layer               │
│  ├─ DataSource (Connection Pool)  │
│  ├─ PreparedStatement Caching     │
│  └─ Transaction Management        │
└──────────────┬───────────────────┘
               │
┌──────────────▼───────────────────┐
│   SQLite Database                 │
│  ├─ VCS Log Index Table           │
│  ├─ Code Index Table              │
│  └─ Metadata Tables               │
└──────────────────────────────────┘
```

### Connection Management

```kotlin
// File: platform/sqlite/src/com/intellij/database/sqlite/ConnectionPool.kt

class SqliteConnectionPool(
    databasePath: Path,
    maxConnections: Int = 10
) {
    private val dataSource = HikariDataSource(HikariConfig().apply {
        jdbcUrl = "jdbc:sqlite:${databasePath}"
        maximumPoolSize = maxConnections
        minimumIdle = 2
        connectionTimeout = 30000
        idleTimeout = 600000
        maxLifetime = 1800000
    })

    fun <T> withConnection(block: (Connection) -> T): T {
        return dataSource.connection.use(block)
    }

    fun close() {
        dataSource.close()
    }
}
```

## Configuration Storage

### Project Configuration

**Location**: `.idea/` directory in project root

```
.idea/
├── modules.xml              # Module definitions
├── misc.xml                 # Project settings
├── compiler.xml             # Compiler options
├── vcs.xml                  # VCS configuration
├── runConfigurations/       # Run/debug configs
├── codeStyleSettings.xml    # Code formatting
├── inspectionProfiles/      # Inspection settings
└── libraries/               # Library definitions
```

### User Configuration

**Location**: `~/.config/JetBrains/IntelliJIdea[version]/`

```
~/.config/JetBrains/IntelliJIdea<version>/
├── ide.general.xml          # General IDE settings
├── editor.xml               # Editor preferences
├── keymap.xml               # Keyboard shortcuts
├── colors.scheme.xml        # Color scheme
├── projectView.xml          # Project view settings
└── options/                 # Additional settings
```

### Configuration Storage in Code

```kotlin
// File: platform/configuration-store-impl/src/...

class ConfigurationStore {

    fun loadProjectSettings(project: Project): Settings {
        val configDir = project.basePath?.resolve(".idea") ?: return defaultSettings
        val miscXml = configDir.resolve("misc.xml")
        return parseSettings(miscXml)
    }

    fun saveProjectSettings(project: Project, settings: Settings) {
        val configDir = project.basePath?.resolve(".idea") ?: return
        val miscXml = configDir.resolve("misc.xml")
        writeSettings(miscXml, settings)
    }
}
```

## VCS Log Database

### VCS Log Storage Backend

**Module**: `platform/vcs-log-impl/src/com/intellij/vcs/log/data/index/`

### SQLite-Based VCS Log Storage

```kotlin
// File: platform/sqlite/src/.../SqliteVcsLogStorageBackend.kt

class SqliteVcsLogStorageBackend(
    private val project: Project
) : VcsLogStorageBackend {

    private val repository = VcsLogRepository(dataSource)

    override fun flush() {
        // Persist in-memory cache to SQLite
        pendingCommits.forEach { commit ->
            repository.insertCommit(commit)
        }
        pendingCommits.clear()
    }

    override fun readAllHashes(): Set<CommitHash> {
        return repository.getAllCommitHashes()
    }

    override fun getFullCommitDetails(hash: CommitHash): CommitDetails? {
        return repository.getCommitDetails(hash)
    }
}
```

### Querying VCS Log

```kotlin
// File: platform/vcs-log-impl/src/.../VcsLogDataManager.kt

class VcsLogDataManager(project: Project) {

    fun getLogByAuthor(author: String): List<CommitInfo> {
        return backend.getCommitsByAuthor(author)
    }

    fun getLogInDateRange(from: Date, to: Date): List<CommitInfo> {
        return backend.getCommitsByDateRange(from.time, to.time)
    }

    fun searchCommits(query: String): List<CommitInfo> {
        return backend.searchCommits(query)
    }
}
```

## Code Indexing

### Indexing Architecture

```kotlin
// File: platform/indexing-impl/src/.../FileBasedIndex.kt

interface FileBasedIndex {

    fun <K, V> getIndex(indexId: ID<K, V>): FileBasedIndexExtension<K, V>

    fun <K, V> getValues(
        indexId: ID<K, V>,
        key: K,
        scope: GlobalSearchScope
    ): Collection<V>

    fun <K, V> processValues(
        indexId: ID<K, V>,
        key: K,
        scope: GlobalSearchScope,
        processor: ValueProcessor<V>
    ): Boolean
}
```

### Creating Custom Indices

```kotlin
// File: example-plugin/src/.../MyFileIndex.kt

class MyFileIndex : FileBasedIndexExtension<String, MyData>() {

    companion object {
        val ID: ID<String, MyData> = ID.create("my.custom.index")
    }

    override fun getName() = ID

    override fun getKeyDescriptor(): KeyDescriptor<String> {
        return EnumeratorStringDescriptor()
    }

    override fun getValueExternalizer(): DataExternalizer<MyData> {
        return MyDataExternalizer()
    }

    override fun getInputFilter(): FileBasedIndex.InputFilter {
        return FileBasedIndex.InputFilter { file ->
            file.fileType == MyFileType.INSTANCE
        }
    }

    override fun dependsOnFileContent() = true

    override fun map(
        inputData: FileContent
    ): Map<String, MyData> {
        val result = mutableMapOf<String, MyData>()
        // Extract and index data
        return result
    }

    override fun getVersion() = 1
}
```

## Custom Persistence

### Saving Project State

```kotlin
// File: my-plugin/src/.../MyProjectComponent.kt

class MyProjectComponent : PersistentStateComponent<MyState> {

    data class MyState(
        var lastOpenFile: String? = null,
        var recentSearches: List<String> = emptyList()
    )

    private var state = MyState()

    override fun getState() = state

    override fun loadState(state: MyState) {
        this.state = state
    }

    override fun noStateLoaded() {
        // Initialize default state
        state = MyState()
    }
}
```

### Registering Component

In `plugin.xml`:

```xml
<idea-plugin>
  <projectService
      serviceImplementation="com.example.MyProjectComponent"
      serviceInterface="com.example.IMyService"/>
</idea-plugin>
```

### Accessing Component

```kotlin
val component = project.getService(MyProjectComponent::class.java)
val state = component.state
```

## Troubleshooting

### Issue: Database Corruption

```bash
# Check database integrity
sqlite3 ~/.cache/JetBrains/IntelliJIdea*/db.sqlite "PRAGMA integrity_check;"

# Fix corruption
sqlite3 ~/.cache/JetBrains/IntelliJIdea*/db.sqlite ".recover" | sqlite3 ~/db_recovered.sqlite

# Delete and rebuild (IDE will recreate)
rm -rf ~/.cache/JetBrains/IntelliJIdea*/
# Restart IDE to rebuild indices
```

### Issue: Indices Corrupted

```bash
# Clear index cache
rm -rf ~/.cache/JetBrains/IntelliJIdea*/caches/

# IDE will rebuild indices on restart
# This may take several minutes
```

### Issue: Slow Database Queries

```sql
-- Analyze table statistics
ANALYZE vcs_log_index;

-- Check for missing indices
PRAGMA index_list(vcs_log_index);

-- Optimize database
VACUUM;
PRAGMA optimize;
```

### Issue: High Memory Usage

```kotlin
// Check connection pool settings
val config = HikariConfig()
config.maximumPoolSize = 5      // Reduce connections
config.idleTimeout = 600000      // Increase timeout
```

## Performance Optimization

### Index Maintenance

```sql
-- Rebuild indices for better performance
REINDEX vcs_log_index;

-- Defragment database
VACUUM INTO '/tmp/db.backup.sqlite';
```

### Batch Operations

```kotlin
// Efficient batch insert
repository.batchInsert(commits) { conn ->
    val statement = conn.prepareStatement(
        "INSERT INTO vcs_log_index VALUES (?, ?, ?, ?)"
    )

    commits.forEach { commit ->
        statement.setString(1, commit.hash)
        statement.setString(2, commit.author)
        statement.setLong(3, commit.timestamp)
        statement.setString(4, commit.message)
        statement.addBatch()
    }

    statement.executeBatch()
}
```

## Next Steps

1. ✅ Understand persistence architecture
2. 📦 Review [Adding New Features](./ADDING_NEW_FEATURES.md) for integration examples
3. 🔍 Explore VCS log implementation in `platform/vcs-log-impl/`
4. 💾 Implement persistent storage for your feature

---

**Last Updated**: January 2026
