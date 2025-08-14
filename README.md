# Checkstyle Configuration Project

This project contains reusable Checkstyle configuration files that can be used across multiple Maven projects.

## Files Included

- `checkstyle.xml` - Main Checkstyle configuration with basic rules
- `checkstyle-suppressions.xml` - Suppressions file to exclude specific files/packages

## Usage in Other Projects

### 1. Add this project as a dependency

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>checkstyle-config</artifactId>
    <version>1.0.0</version>
</dependency>
```

### 2. Configure Checkstyle Maven Plugin

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-checkstyle-plugin</artifactId>
    <version>3.3.0</version>
    <configuration>
        <configLocation>checkstyle.xml</configLocation>
        <suppressionsLocation>checkstyle-suppressions.xml</suppressionsLocation>
        <encoding>UTF-8</encoding>
        <consoleOutput>true</consoleOutput>
        <failsOnError>true</failsOnError>
    </configuration>
    <dependencies>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>checkstyle-config</artifactId>
            <version>1.0.0</version>
        </dependency>
    </dependencies>
</plugin>
```

## Current Rules

1. **UnusedImports** - Detects unused import statements
2. **Indentation** - Enforces 4-space indentation

## Building

```bash
mvn clean install
```