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
