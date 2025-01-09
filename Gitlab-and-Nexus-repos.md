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


# What if I don't have an init file or what if I want to encrypt my password?

Certainly! Let's address both of your questions:

---

### **1. How Do I Encrypt My Token?**

Storing sensitive information like tokens and passwords securely is crucial. While Gradle doesn't provide built-in encryption for properties, you can avoid hardcoding tokens by using **environment variables** or **external encrypted files**.

#### **Option A: Use Environment Variables**

Set your tokens as environment variables on your system. This way, they're not stored in any file and are less likely to be accidentally committed to version control.

**Set Environment Variables:**

- **Linux/macOS:**
  ```bash
  export NEXUS_USERNAME=your-nexus-username
  export NEXUS_PASSWORD=your-nexus-password
  export GITLAB_TOKEN=your-gitlab-private-token
  ```
- **Windows (Command Prompt):**
  ```cmd
  set NEXUS_USERNAME=your-nexus-username
  set NEXUS_PASSWORD=your-nexus-password
  set GITLAB_TOKEN=your-gitlab-private-token
  ```

**Update `build.gradle.kts` or `init.gradle.kts`:**

```kotlin
repositories {
    maven {
        url = uri("https://nexus.example.com/repository/maven-public/")
        credentials {
            username = System.getenv("NEXUS_USERNAME")
            password = System.getenv("NEXUS_PASSWORD")
        }
    }
    maven {
        url = uri("https://gitlab.example.com/api/v4/projects/<PROJECT_ID>/packages/maven")
        credentials(HttpHeaderCredentials::class) {
            name = "Private-Token"
            value = System.getenv("GITLAB_TOKEN")
        }
        authentication {
            create<HttpHeaderAuthentication>("header")
        }
    }
}
```

#### **Option B: Use Gradle's Credentials Plugin**

For more advanced encryption, consider using a plugin like **Gradle Credentials Plugin** (`nu.studer.credentials`), which allows secure storage of credentials.

**1. Apply the Plugin:**

```kotlin
plugins {
    id("nu.studer.credentials") version "3.0"
}
```

**2. Store Credentials Securely:**

Run these commands to store your credentials:

```bash
./gradlew credentials --key nexusUsername --value your-nexus-username
./gradlew credentials --key nexusPassword --value your-nexus-password
./gradlew credentials --key gitlabToken --value your-gitlab-private-token
```

**3. Access Credentials in Your Script:**

```kotlin
repositories {
    maven {
        url = uri("https://nexus.example.com/repository/maven-public/")
        credentials {
            username = credentials["nexusUsername"]
            password = credentials["nexusPassword"]
        }
    }
    maven {
        url = uri("https://gitlab.example.com/api/v4/projects/<PROJECT_ID>/packages/maven")
        credentials(HttpHeaderCredentials::class) {
            name = "Private-Token"
            value = credentials["gitlabToken"]
        }
        authentication {
            create<HttpHeaderAuthentication>("header")
        }
    }
}
```

#### **Option C: Use a Secure External File**

You can store your credentials in a file that's not checked into version control, such as `~/.gradle/gradle.properties`.

**1. Create `gradle.properties`:**

Place it in your Gradle user home directory (`~/.gradle/`).

**2. Add Credentials:**

```properties
nexusUsername=your-nexus-username
nexusPassword=your-nexus-password
gitlabToken=your-gitlab-private-token
```

**3. Update Your Script:**

```kotlin
repositories {
    maven {
        url = uri("https://nexus.example.com/repository/maven-public/")
        credentials {
            username = findProperty("nexusUsername") as String?
            password = findProperty("nexusPassword") as String?
        }
    }
    maven {
        url = uri("https://gitlab.example.com/api/v4/projects/<PROJECT_ID>/packages/maven")
        credentials(HttpHeaderCredentials::class) {
            name = "Private-Token"
            value = findProperty("gitlabToken") as String?
        }
        authentication {
            create<HttpHeaderAuthentication>("header")
        }
    }
}
```

**Security Note:** Ensure that `gradle.properties` in your user home is secured and not added to version control.

---

### **2. What If I Don't Have an `init.gradle.kts` File?**

The `init.gradle.kts` file is not created by default. It's used for global Gradle configurations and applies to all builds executed by the Gradle installation.

#### **Creating an `init.gradle.kts` File**

**1. Locate Gradle's User Home Directory:**

- By default, it's located at:
  - **Linux/macOS:** `~/.gradle/`
  - **Windows:** `%USERPROFILE%\.gradle\`

**2. Create the File:**

- Create a new file named `init.gradle.kts` in the `.gradle` directory.

**3. Add Your Global Configuration:**

```kotlin
allprojects {
    repositories {
        // Clear any existing repositories
        repositories.clear()
        
        // Nexus repository for reading dependencies
        maven {
            url = uri("https://nexus.example.com/repository/maven-public/")
            credentials {
                username = System.getenv("NEXUS_USERNAME") // Or use another method as discussed
                password = System.getenv("NEXUS_PASSWORD")
            }
        }
        
        // GitLab Maven repository for reading dependencies
        maven {
            url = uri("https://gitlab.example.com/api/v4/projects/<PROJECT_ID>/packages/maven")
            credentials(HttpHeaderCredentials::class) {
                name = "Private-Token"
                value = System.getenv("GITLAB_TOKEN")
            }
            authentication {
                create<HttpHeaderAuthentication>("header")
            }
        }
    }
}
```

**4. Save the File**

- Ensure the file is saved with the correct `.gradle.kts` extension.

#### **Alternative: Use Project-Level Configuration**

If you prefer not to use an `init.gradle.kts` file, you can:

- **Define Repositories in Each Project's `build.gradle.kts`:**

  Add the repository configuration to the `repositories` block in each project's `build.gradle.kts`.

- **Create a `buildSrc` Directory for Shared Logic:**

  - Create a `buildSrc` directory in your project root.
  - Place shared Gradle logic there, but note that this applies per project, not globally.

#### **Why Use `init.gradle.kts`?**

- **Centralized Configuration:** Apply settings across all projects without duplication.
- **Consistency:** Ensures all builds use the same repositories and configurations.
- **Ease of Maintenance:** Update one file to change settings for all builds.

---

### **Summary**

- **Encrypting Tokens:** Use environment variables or secure plugins to avoid hardcoding sensitive information.
- **Creating `init.gradle.kts`:** Manually create the file in your Gradle user home directory to set up global configurations.

---

