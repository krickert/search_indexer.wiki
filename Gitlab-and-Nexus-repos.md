Here's a clean setup for your Java project using Kotlin Gradle DSL syntax:

### `build.gradle.kts`
```kotlin
plugins {
    java
    `maven-publish`
}

group = "com.example" // Replace with your group ID
version = "1.0.0"     // Replace with your version

repositories {
    // Nexus repository for reading dependencies
    maven {
        url = uri("https://nexus.example.com/repository/maven-public/") // Replace with your Nexus URL
        credentials {
            username = "your-nexus-username" // Replace with Nexus username
            password = "your-nexus-password" // Replace with Nexus password
        }
    }
    
    // GitLab Maven repository for reading dependencies
    maven {
        url = uri("https://gitlab.example.com/api/v4/projects/<PROJECT_ID>/packages/maven") // Replace with GitLab Maven URL
        credentials(HttpHeaderCredentials::class) {
            name = "Private-Token"
            value = "your-gitlab-private-token" // Replace with GitLab personal access token
        }
        authentication {
            create<HttpHeaderAuthentication>("header")
        }
    }
}

dependencies {
    implementation("org.apache.commons:commons-lang3:3.12.0") // Example dependency
    testImplementation("junit:junit:4.13.2") // Example test dependency
}

tasks.test {
    useJUnitPlatform()
}

publishing {
    publications {
        create<MavenPublication>("mavenJava") {
            from(components["java"])
        }
    }
    repositories {
        // GitLab Maven repository for publishing artifacts
        maven {
            url = uri("https://gitlab.example.com/api/v4/projects/<PROJECT_ID>/packages/maven") // Replace with GitLab Maven URL
            credentials(HttpHeaderCredentials::class) {
                name = "Private-Token"
                value = "your-gitlab-private-token" // Replace with GitLab personal access token
            }
            authentication {
                create<HttpHeaderAuthentication>("header")
            }
        }
    }
}
```

### Key Points
1. **Repositories Block**:
   - Nexus: Set up for reading dependencies.
   - GitLab: Set up for both reading and publishing dependencies.
2. **No Maven Central**:
   - `mavenCentral()` is omitted, ensuring Maven Central is not used.

### How to Use
1. Replace placeholders:
   - `https://nexus.example.com/repository/maven-public/`: Your Nexus repository URL.
   - `your-nexus-username` and `your-nexus-password`: Nexus credentials.
   - `https://gitlab.example.com/api/v4/projects/<PROJECT_ID>/packages/maven`: Your GitLab Maven repository URL.
   - `your-gitlab-private-token`: Your GitLab personal access token.
2. Build your project:
   ```bash
   ./gradlew build
   ```
3. Publish to GitLab:
   ```bash
   ./gradlew publish
   ```


# global setup

To set up your repository configuration globally in Gradle, you can use an `init.gradle.kts` file (or `init.gradle` for Groovy-based DSL). This file allows you to define shared configurations for all projects on a machine. Here's how to do it:

---

### 1. **Locate or Create the `init.gradle.kts` File**
Gradle looks for `init.gradle.kts` in the following locations:
- **User-specific**: `~/.gradle/init.gradle.kts` (preferred for global setup)
- **System-wide**: `<GRADLE_HOME>/init.gradle.kts` (applies to all users on the system)

---

### 2. **Define Global Repository Configuration**
Edit or create the `init.gradle.kts` file with the following content:

```kotlin
allprojects {
    repositories {
        // Nexus repository for reading dependencies
        maven {
            url = uri("https://nexus.example.com/repository/maven-public/") // Replace with your Nexus URL
            credentials {
                username = "your-nexus-username" // Replace with Nexus username
                password = "your-nexus-password" // Replace with Nexus password
            }
        }

        // GitLab Maven repository for reading dependencies
        maven {
            url = uri("https://gitlab.example.com/api/v4/projects/<PROJECT_ID>/packages/maven") // Replace with GitLab Maven URL
            credentials(HttpHeaderCredentials::class) {
                name = "Private-Token"
                value = "your-gitlab-private-token" // Replace with GitLab personal access token
            }
            authentication {
                create<HttpHeaderAuthentication>("header")
            }
        }
    }
}
```

---

### 3. **Disable Maven Central Globally**
Ensure Maven Central is not included in any project by overriding the default repositories. You can add this to the same `init.gradle.kts` file:

```kotlin
allprojects {
    repositories {
        clear() // Remove all default repositories
        // Add only Nexus and GitLab as defined above
    }
}
```

---

### 4. **Secure Credentials**
Avoid hardcoding sensitive credentials in `init.gradle.kts`. Instead, store them in `~/.gradle/gradle.properties`:

```properties
nexusUsername=your-nexus-username
nexusPassword=your-nexus-password
gitlabToken=your-gitlab-private-token
```

Update `init.gradle.kts` to reference these properties:
```kotlin
repositories {
    maven {
        url = uri("https://nexus.example.com/repository/maven-public/")
        credentials {
            username = gradle.properties["nexusUsername"] as String
            password = gradle.properties["nexusPassword"] as String
        }
    }
    maven {
        url = uri("https://gitlab.example.com/api/v4/projects/<PROJECT_ID>/packages/maven")
        credentials(HttpHeaderCredentials::class) {
            name = "Private-Token"
            value = gradle.properties["gitlabToken"] as String
        }
        authentication {
            create<HttpHeaderAuthentication>("header")
        }
    }
}
```

---

### 5. **Verify the Setup**
1. Run a Gradle command in any project:
   ```bash
   ./gradlew dependencies
   ```
2. Check if Gradle only uses Nexus and GitLab as defined globally.

---

### Benefits of Global Setup
- Centralized management of repository configurations.
- Reduces duplication across multiple projects.
- Secure storage of credentials using `gradle.properties`.
