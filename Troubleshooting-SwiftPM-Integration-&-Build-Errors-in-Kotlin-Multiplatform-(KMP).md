# Troubleshooting SwiftPM Integration & Build Errors in Kotlin Multiplatform (KMP)

This guide addresses common build issues, file lock conflicts, and dangling symbolic link errors when using Swift Package Manager dependencies (`swiftPMDependencies`) in Kotlin Multiplatform projects.

---

## Architecture Overview

When using `swiftPMDependencies` in a KMP project (e.g., embedding `firebase-ios-sdk` or `GoogleSignIn-iOS`), the Kotlin Gradle Plugin (KGP) manages Swift packages as follows:

1. **Synthetic SPM Project**: KGP generates a synthetic Swift Package Manager project inside `build/kotlin/swiftSyntheticPackages/`.
2. **Linked Package Symlink**: KGP creates a symbolic link at `sampleApp/iosApp/KotlinMultiplatformLinkedPackage` pointing to `../../build/kotlin/swiftSyntheticPackages/<hash>`.
3. **C-Interop Binding**: Kotlin/Native uses Xcode's SPM package graph to resolve Objective-C / Swift headers and build Kotlin interop bindings.

---

## Common Issues & Root Causes

### 1. `error: Failed to create directory .../KotlinMultiplatformLinkedPackage`

#### Symptom
After running `./gradlew clean` and rebuilding, the build fails with:
```text
Task :sampleApp:shared:compileKotlinIosArm64 UP-TO-DATE
error: Failed to create directory '/path/to/project/sampleApp/iosApp/KotlinMultiplatformLinkedPackage'
```

#### Cause
Running `./gradlew clean` deletes the target directory inside `build/`, leaving `sampleApp/iosApp/KotlinMultiplatformLinkedPackage` as a **dangling symbolic link**. On subsequent builds, Java/Kotlin attempts to create the directory (`mkdir`), which fails because a file entry (the dangling symlink) already exists at that path.

---

### 2. `java.io.IOException: Unable to delete directory .../swiftPMCheckouts`

#### Symptom
Executing `./gradlew clean` fails with:
```text
Execution failed for task ':sampleApp:shared:cleanSwiftImportFingerprintArtifacts'.
> java.io.IOException: Unable to delete directory '/path/to/project/build/kotlin/swiftPMCheckouts/838a711186'
  Failed to delete some children. This might happen because a process has files open or has its working directory set in the target directory.
```

#### Cause
Even if the Xcode GUI is closed, background processes such as macOS **`SourceKitService`** (used for Swift indexing) or **Android Studio's IDE VFS/Kotlin plugin** hold active file descriptors on header files (`.h`) and `.xcframework` bundles inside `build/kotlin/swiftPMCheckouts/`. 

Gradle's default Java-based `Delete` task (`Files.walkFileTree`) fails when attempting to delete directories containing open file handles.

---

### 3. "Synthetic project regenerated" Error When Running from Android Studio

#### Symptom
Clicking **Run** (`iosApp`) in Android Studio after `clean` fails with:
```text
:sampleApp:shared:generateSyntheticLinkageSwiftPMImportProjectForEmbedAndSignLink FAILED
Synthetic project regenerated
Please go to Tools -> Swift Package Manager -> Resolve Dependencies
Synthetic linkage package files changed during the build:
+ Package.swift (added)
+ Sources/KotlinMultiplatformLinkedPackage/...
```

#### Cause
- KGP deliberately halts the build when `Package.swift` is created or modified to ensure Xcode/SPM resolves dependencies first.
- Scripts placed inside **Xcode's Build Phase** do not run because Android Studio invokes Gradle tasks *before* launching Xcode. When Gradle fails early, execution never reaches Xcode.

---

## Automated Solutions & Gradle Configurations

To resolve these issues permanently across IDEs and command-line builds, add the following configurations to your Gradle build scripts.

### Solution 1: Robust Clean & Symlink Removal (`build.gradle.kts`)

Configure the root `clean` and `cleanSwiftImportFingerprintArtifacts` tasks to perform POSIX-level deletion (`rm -rf`) in `doFirst`, and clear default Java target files:

```kotlin
// Root build.gradle.kts
plugins {
    base // Ensures 'clean' task is registered in root project
    // ... other plugins
}

tasks.named<Delete>("clean") {
    // Prevent Java NIO FileVisitor from throwing IOException on open file handles
    setDelete(emptySet<Any>())
    doFirst {
        val buildDir = project.projectDir.resolve("build")
        val symlink = project.projectDir.resolve("sampleApp/iosApp/KotlinMultiplatformLinkedPackage")
        project.providers.exec {
            commandLine("rm", "-rf", buildDir.absolutePath, symlink.absolutePath)
            isIgnoreExitValue = true
        }
    }
}

allprojects {
    tasks.matching { it.name == "cleanSwiftImportFingerprintArtifacts" }.configureEach {
        (this as? Delete)?.setDelete(emptySet<Any>())
        doFirst {
            val syntheticDir = project.rootProject.projectDir.resolve("build/kotlin")
            project.providers.exec {
                commandLine("rm", "-rf", syntheticDir.absolutePath)
                isIgnoreExitValue = true
            }
        }
    }
}
```

---

### Solution 2: Automatic SwiftPM Dependency Resolution (`sampleApp/shared/build.gradle.kts`)

Add a custom Gradle task to automatically resolve SPM package dependencies whenever synthetic packages are regenerated:

```kotlin
// sampleApp/shared/build.gradle.kts
import javax.inject.Inject
import org.gradle.process.ExecOperations

abstract class ResolveSwiftPMTask @Inject constructor(
    private val execOperations: ExecOperations
) : DefaultTask() {
    @TaskAction
    fun run() {
        println("🔄 Automatically resolving SwiftPM dependencies for iosApp.xcodeproj...")
        val rootPath = project.rootDir.absolutePath
        execOperations.exec {
            commandLine("xcodebuild", "-resolvePackageDependencies", "-project", "$rootPath/sampleApp/iosApp/iosApp.xcodeproj", "-scheme", "iosApp")
            isIgnoreExitValue = true
        }
    }
}

val resolveSwiftPM = tasks.register<ResolveSwiftPMTask>("resolveSwiftPMDependencies") {
    description = "Automatically resolves SwiftPM package dependencies for Xcode project"
    group = "build"
}

// Automatically trigger resolution whenever synthetic SPM project files are regenerated
tasks.matching { it.name.startsWith("generateSyntheticLinkageSwiftPMImportProject") }.configureEach {
    finalizedBy(resolveSwiftPM)
}
```

---

## Quick Reference / Troubleshooting Commands

| Goal | Command / Action |
| :--- | :--- |
| **Manual Symlink Clean** | `rm -rf sampleApp/iosApp/KotlinMultiplatformLinkedPackage` |
| **Manual Force Clean Build** | `rm -rf build && ./gradlew assemble` |
| **Manual SPM Resolve (CLI)** | `xcodebuild -resolvePackageDependencies -project sampleApp/iosApp/iosApp.xcodeproj -scheme iosApp` |
| **Android Studio IDE Option** | **Tools** -> **Swift Package Manager** -> **Resolve Dependencies** |

---

## Summary

With these fixes applied:
- Running `./gradlew clean` safely removes all build artifacts and dangling symlinks without file locking errors.
- Building from Android Studio or Xcode automatically resolves SwiftPM package dependencies when `Package.swift` changes.