# Checkstyle Configuration Project

This project contains reusable Checkstyle configuration files that can be used across multiple Maven projects.

## Files Included

- `checkstyle.xml` - Main Checkstyle configuration with basic rules
- `checkstyle-suppressions.xml` - Default suppressions file (can be overridden in consuming projects)

## Usage in Other Projects

### 1. Add this project as a dependency

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>checkstyle-config</artifactId>
    <version>1.0.1</version>
</dependency>
```

### 2. Configure Checkstyle Maven Plugin

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-checkstyle-plugin</artifactId>
    <version>3.5.0</version>
    <configuration>
        <configLocation>checkstyle.xml</configLocation>
        <encoding>UTF-8</encoding>
        <consoleOutput>true</consoleOutput>
        <failsOnError>true</failsOnError>
    </configuration>
    <dependencies>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>checkstyle-config</artifactId>
            <version>1.0.1</version>
        </dependency>
        <dependency>
            <groupId>com.puppycrawl.tools</groupId>
            <artifactId>checkstyle</artifactId>
            <version>10.26.1</version>
        </dependency>
    </dependencies>
</plugin>
```

### 3. Optional: Override Suppressions

To use custom suppressions, create `checkstyle-suppressions.xml` in your project's `src/main/resources/` directory. If not provided, the default suppressions from the dependency will be used.

## Current Rules

This configuration implements Google Java Style Guide standards including:

- **Naming conventions** - Package, class, method, variable naming
- **Import organization** - Proper import ordering and no star imports
- **Code formatting** - 100 character line limit, 2-space indentation
- **Whitespace** - Consistent spacing around operators and keywords
- **Block structure** - Proper brace placement and required braces
- **Common coding issues** - Empty statements, equals/hashCode, boolean simplification
- **Class design** - Visibility modifiers, utility class constructors
- **File structure** - Maximum file/method lengths, parameter limits
- **Final variables** - Enforce final for local variables and parameters when not modified
- **String handling** - Detect string literal equality issues
- **Complexity control** - Cyclomatic complexity, nested depth limits
- **Code organization** - One statement per line, declaration order
- **Best practices** - Missing @Override, unnecessary parentheses, parameter assignment

## Checkstyle Version

This configuration is compatible with Checkstyle 10.26.1 (latest stable version).

## Building

```bash
mvn clean install
```