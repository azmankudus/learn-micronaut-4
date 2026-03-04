<a id="top"></a>

<h1 align="center">🚀 LEARN : MICRONAUT 4</h1>

<p align="center">
  <strong>Cloud-Native • Serverless-Ready • Ultra-Low Latency • GraalVM Optimized</strong>
</p>

<p align="center">
  <i>The Ultimate Playground for Blazing-Fast Microservices with <b>Micronaut Framework 4</b> — because life's too short for slow apps.</i>
</p>

<p align="center">
  <a href="https://micronaut.io/">
    <img src="https://img.shields.io/badge/Micronaut-4.10.9-blue?style=for-the-badge&logo=micronaut&logoColor=white" alt="Micronaut Version" />
  </a>
  <a href="https://jdk.java.net/21/">
    <img src="https://img.shields.io/badge/JDK-21-orange?style=for-the-badge&logo=openjdk&logoColor=white" alt="JDK Version" />
  </a>
  <a href="https://gradle.org/">
    <img src="https://img.shields.io/badge/Build-Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white" alt="Build System" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License" />
  </a>
  <span style="float: right;">[🔝](#top)</span>
</p>

---

## 📋 Table of Contents

- [🎯 About This Project](#about-project)
  - [Micronaut Project Types](#project-types)
  - [Major Micronaut Components](#major-components)
  - [Our Stack](#our-stack)
- [🏗️ Getting Started](#getting-started)
  - [Option A: Micronaut Launch (The Web Way)](#option-a)
  - [Option B: cURL / API (The HTTP Way)](#option-b)
  - [Option C: mn CLI (The Terminal Way)](#option-c)
- [📦 Post-Generation Setup](#post-setup)
  - [Version Catalog](#version-catalog)
  - [YAML Configuration](#yaml-config)
  - [Modern Package Structure](#package-structure)
- [🛠️ IDE Setup](#ide-setup)
- [▶️ Run It!](#run-it)
  - [⚡ Development Workflow](#dev-workflow)
  - [🧪 Testing with Flavor](#testing)
- [🚀 Native Image (GraalVM)](#native-image)
- [📚 Resources](#resources)
- [📄 License](#license)

---

## <a id="about-project"></a>🎯 About This Project <span style="float: right;">[🔝](#top)</span>

This is a hands-on learning project for [Micronaut Framework 4](https://micronaut.io/) — the modern, JVM-based, full-stack framework built for **speed**, **modularity**, and developer happiness. 🎉

### <a id="project-types"></a>🧬 Micronaut Project Types <span style="float: right;">[🔝](#top)</span>

Micronaut can scaffold different types of applications depending on your use case:

| Type | Command | Description |
|---|---|---|
| 🌐 **Server Application** | `create-app` | The classic — an HTTP server app with REST endpoints, perfect for APIs and microservices |
| 💻 **CLI Application** | `create-cli-app` | A command-line app powered by [Picocli](https://picocli.info/), great for tools, scripts, and batch jobs |
| ⚡ **Serverless Function** | `create-function-app` | Lightweight function for AWS Lambda, Google Cloud Functions, or Azure Functions |
| 📨 **Messaging Application** | `create-messaging-app` | Event-driven app using Kafka, RabbitMQ, or Nats |
| 🔗 **gRPC Application** | `create-grpc-app` | High-performance RPC with Protocol Buffers |

> [!NOTE]
> In this project, we're using **`create-app`** (Server Application) — the bread and butter for building REST APIs and web backends. 🍞🧈

### <a id="major-components"></a>🧩 Major Micronaut Components <span style="float: right;">[🔝](#top)</span>

Micronaut's modular architecture is organized into functional "feature" groups. Here are the heavy hitters you'll find in the [Micronaut Launch](https://micronaut.io/launch) feature dialog:

| Category | Description |
|---|---|
| 🏗️ **Core** | The lightning-fast foundation: Dependency Injection (DI), AOP, Bean Introspection, and the core runtime. |
| 🌐 **Web** | High-performance, reactive HTTP server (Netty/Jot), REST API support, and sophisticated routing. |
| 💻 **CLI** | Native command-line application support powered by [Picocli](https://picocli.info/). |
| 📊 **Data** | Compile-time data repositories for SQL (JPA, JDBC), NoSQL (MongoDB, Redis), and more. |
| 🛡️ **Security** | Production-ready AuthN/AuthZ: JWT, OAuth2, OpenID Connect, LDAP, and X.509. |
| 🩺 **Management** | Essential monitoring: Health checks, Metrics (Micrometer), Thread Dumps, and Log management. |
| ☁️ **Cloud Native** | Deep integrations for AWS, GCP, Azure, Oracle Cloud, and Kubernetes. |
| 📨 **Messaging** | Event-driven power with Kafka, RabbitMQ, MQTT, and Nats.io. |
| 🧬 **Resilience** | Keep things running with Retry, Circuit Breaker, and Fallback advice. |
| 🗺️ **Tracing & Config** | Distributed Tracing (Zipkin, Jaeger) and Config (Consul, Vault). |
| 🚥 **Validation** | Ultra-efficient Bean Validation (JSR-380) performed at compile-time. |
| 🖼️ **View Rendering** | Server-side templates using Thymeleaf, JTE, Rocker, Handlebars, etc. |
| 🧠 **AI & LLM** | Next-gen integrations with LangChain4j and the Model Context Protocol (MCP). |

### <a id="our-stack"></a>🧰 Our Stack <span style="float: right;">[🔝](#top)</span>

We're going with the *chef's-kiss* combo:

| Ingredient | Choice |
|---|---|
| ☕ JDK | **21** (LTS, Virtual Threads, Records & more!) |
| 🐘 Build Tool | **Gradle** with **Kotlin DSL** (`.kts`) |
| 📦 Dependency Management | **Version Catalog** (`libs.versions.toml`) |
| ⚙️ App Configuration | **YAML** format |
| 🏛️ Package Structure | **Modern Java** (feature-based) |

---

## <a id="getting-started"></a>🏗️ Getting Started <span style="float: right;">[🔝](#top)</span>

You have **three delightful ways** to bootstrap your Micronaut 4 project. Pick your adventure! 🗺️

---

### <a id="option-a"></a>🌐 Option A: Micronaut Launch (The Web Way) 🖱️ <span style="float: right;">[🔝](#top)</span>

> *Point. Click. Download. Profit.*

1. **Navigate** to **[https://micronaut.io/launch](https://micronaut.io/launch)**

2. **Configure** your project with these settings:

   | Setting | Value |
   |---|---|
   | **Application Type** | `Micronaut Application` |
   | **Java Version** | `21` ☕ |
   | **Name** | `learn-micronaut-4` (or your project name) |
   | **Base Package** | `com.example` (or your domain) |
   | **Build Tool** | `Gradle Kotlin` |
   | **Test Framework** | `JUnit` |
   | **Language** | `Java` |

3. **Add Features** *(optional but fun!)* — click the **"Features"** button and search for goodies like:
   - `yaml-config` — ensures YAML configuration support
   - `logback` — structured logging
   - `http-client` — declarative HTTP clients
   - Any other features your heart desires 💚

4. **Click** the big shiny **"Generate Project"** button ⬇️

5. **Download** the ZIP, extract it, and open it in your favorite IDE:

   ```bash
   unzip learn-micronaut-4.zip
   cd learn-micronaut-4
   ```

6. **Celebrate** 🎊 — you have a running Micronaut 4 project!

> [!TIP]
> You can also use the **"Preview"** button to peek at the generated `build.gradle.kts` and project structure before downloading. Curiosity is a virtue!

---

### <a id="option-b"></a>🌀 Option B: cURL / API (The HTTP Way) 📡 <span style="float: right;">[🔝](#top)</span>

> *Why click when you can `curl`?*

Micronaut Launch exposes a **REST API** — so you can generate your project straight from the terminal without even opening a browser:

```bash
curl --location \
  --output learn-micronaut-4.zip \
  'https://launch.micronaut.io/create/default/com.example.learn-micronaut-4?\
type=DEFAULT&\
lang=JAVA&\
build=GRADLE_KOTLIN&\
test=JUNIT&\
javaVersion=JDK_21&\
features=yaml-config'
```

Then unzip and you're rolling:

```bash
unzip learn-micronaut-4.zip
cd learn-micronaut-4
```

**Handy API endpoints to explore:**

| Endpoint | What It Does |
|---|---|
| `GET /versions` | Lists available Micronaut versions |
| `GET /features` | Lists all available features |
| `GET /application-types` | Lists project types (`DEFAULT`, `CLI`, `FUNCTION`, etc.) |
| `GET /create/default/{package}.{name}` | Generates & downloads a project ZIP |

> [!TIP]
> Bookmark the API docs at **[https://launch.micronaut.io/swagger/views/rapidoc](https://launch.micronaut.io/swagger/views/rapidoc)** to explore all available endpoints. It's an API for generating APIs — how meta! 🤯

---

### <a id="option-c"></a>💻 Option C: mn CLI (The Terminal Way) 🖥️ <span style="float: right;">[🔝](#top)</span>

> *For those who like their projects served fresh from the command line.*

#### Step 1: Install the Micronaut CLI

The recommended way is via [SDKMAN!](https://sdkman.io/) — the Swiss Army knife for managing JDK versions and dev tools:

```bash
# Install SDKMAN! (if you haven't already — you're missing out!)
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"

# Install JDK 21 ☕
sdk install java 21-tem    # or 21-graalce, 21-open, etc.

# Install Micronaut CLI 🚀
sdk install micronaut
```

> [!NOTE]
> Verify your setup with `mn --version` and `java -version`. Make sure Java reports **21** — no time travelers allowed! 🕐

#### Step 2: Create Your Project

Fire up your terminal and unleash the magic:

```bash
mn create-app com.example.learn-micronaut-4 \
  --lang java \
  --build gradle_kotlin \
  --test junit \
  --jdk 21 \
  --features yaml-config
```

Let's break down what's happening here:

| Flag | What It Does |
|---|---|
| `com.example.learn-micronaut-4` | Sets the base package + project name |
| `--lang java` | Language = Java (obviously 😎) |
| `--build gradle_kotlin` | Gradle with Kotlin DSL (`.kts` files) |
| `--test junit` | JUnit 5 for testing |
| `--jdk 21` | Targets JDK 21 |
| `--features yaml-config` | Ensures YAML config support |

> [!TIP]
> Already inside your project directory? Use the `--inplace` flag:
> ```bash
> mn create-app com.example.learn-micronaut-4 --inplace \
>   --lang java --build gradle_kotlin --test junit --jdk 21 --features yaml-config
> ```
> This generates the project right in the current directory. No ZIP. No fuss. ✨

#### Step 3: Explore Available Features

Want to see what's on the menu? 🍽️

```bash
mn create-app --list-features
```

This lists **all** available features you can bolt onto your project — from database drivers to security modules to messaging support. It's like a buffet, but for microservices.

---

## <a id="post-setup"></a>📦 Post-Generation Setup <span style="float: right;">[🔝](#top)</span>

After scaffolding, let's fine-tune the project to match our golden standards. ✨

---

### <a id="version-catalog"></a>📚 Version Catalog (`libs.versions.toml`) <span style="float: right;">[🔝](#top)</span>

> *One file to rule all your dependencies.* 💍

Gradle's [Version Catalog](https://docs.gradle.org/current/userguide/platforms.html#sub:version-catalog) lets you centralize dependency coordinates in a single, declarative TOML file — clean, consistent, and easy to maintain!

> [!IMPORTANT]
> **The Micronaut framework version is managed in `gradle.properties`**, not in the version catalog:
>
> **File:** `gradle.properties`
> ```properties
> micronautVersion=4.10.9
> ```
>
> The Micronaut Gradle plugin reads this property and automatically applies the **Micronaut BOM** (Bill of Materials), which manages versions for all Micronaut modules *and* common third-party libraries (Logback, Jackson, SnakeYAML, etc.). This means **you don't need to specify versions for most libraries** — the BOM handles it! 🎁

**File:** `gradle/libs.versions.toml`

```toml
[versions]
# 🔌 Plugin versions only — library versions are managed by the Micronaut BOM!
micronaut-plugin = "4.6.2"
shadow = "9.3.2"

[libraries]
# No version needed! The Micronaut BOM manages these. 🎯
logback-classic = { module = "ch.qos.logback:logback-classic" }
lombok = { module = "org.projectlombok:lombok" }

[plugins]
micronaut-application = { id = "io.micronaut.application", version.ref = "micronaut-plugin" }
shadow = { id = "com.gradleup.shadow", version.ref = "shadow" }
```

Then reference them in your `build.gradle.kts` like a pro:

```kotlin
plugins {
    alias(libs.plugins.micronaut.application)
    alias(libs.plugins.shadow)
}

dependencies {
    // Look ma, no version strings! The Micronaut BOM takes care of it 🪄
    annotationProcessor(libs.lombok)
    compileOnly(libs.lombok)

    runtimeOnly(libs.logback.classic)
}
```

**How does version management work?** 🤔

| What | Where | Example |
|---|---|---|
| Micronaut framework version | `gradle.properties` | `micronautVersion=4.10.9` |
| Plugin versions | `libs.versions.toml` → `[versions]` | `micronaut-plugin = "4.6.2"` |
| Library coordinates (no version) | `libs.versions.toml` → `[libraries]` | `{ module = "ch.qos.logback:logback-classic" }` |
| Library versions | Managed by **Micronaut BOM** automatically | You don't touch these! 🙌 |

> [!TIP]
> Only add explicit versions to libraries in `[libraries]` if the dependency is **not** managed by the Micronaut BOM (e.g., a niche third-party lib). When in doubt, omit the version and let the BOM do its thing!

---

### <a id="yaml-config"></a>📝 Application Configuration in YAML <span style="float: right;">[🔝](#top)</span>

> *Because YAML > Properties.* (Fight me. 😤)

Micronaut supports YAML configuration out of the box. Your main config lives at:

**File:** `src/main/resources/application.yml`

```yaml
micronaut:
  application:
    name: learn-micronaut-4
  server:
    port: 8080
    cors:
      enabled: true

# Logging levels
logger:
  levels:
    com.example: DEBUG
    io.micronaut: INFO
```

For environment-specific overrides, create additional files:

```
src/main/resources/
├── application.yml              # 🌍 Base config (always loaded)
├── application-dev.yml          # 🛠️ Development overrides
├── application-test.yml         # 🧪 Test overrides
└── application-prod.yml         # 🚀 Production overrides
```

Activate an environment with:

```bash
MICRONAUT_ENVIRONMENTS=dev ./gradlew run
```

> [!TIP]
> YAML lets you use hierarchical keys, which makes complex configuration *way* more readable than flat `.properties` files. Embrace the indentation! 🐍

---

### <a id="package-structure"></a>🏛️ Modern Java Package Structure <span style="float: right;">[🔝](#top)</span>

> *Feature-based packaging — because organizing by layer is so 2010.*

Instead of the traditional `controller/`, `service/`, `repository/` split, we're going with a **modern, feature-based (vertical slice)** structure:

```
src/main/java/com/example/
├── Application.java                          # 🚀 Entry point
│
├── common/                                   # 🔧 Shared stuff
│   ├── exception/
│   │   ├── GlobalExceptionHandler.java
│   │   └── ResourceNotFoundException.java
│   ├── dto/
│   │   └── ApiResponse.java
│   └── config/
│       └── AppConfig.java
│
├── user/                                     # 👤 User feature
│   ├── UserController.java
│   ├── UserService.java
│   ├── UserRepository.java
│   ├── User.java                             # Entity / Domain model
│   └── dto/
│       ├── CreateUserRequest.java
│       └── UserResponse.java
│
├── product/                                  # 📦 Product feature
│   ├── ProductController.java
│   ├── ProductService.java
│   ├── ProductRepository.java
│   ├── Product.java
│   └── dto/
│       ├── CreateProductRequest.java
│       └── ProductResponse.java
│
└── order/                                    # 🛒 Order feature
    ├── OrderController.java
    ├── OrderService.java
    ├── OrderRepository.java
    ├── Order.java
    └── dto/
        ├── CreateOrderRequest.java
        └── OrderResponse.java
```

**Why is this awesome?** 🤔

| Benefit | Description |
|---|---|
| 🎯 **High Cohesion** | Everything related to a feature lives together |
| 🧩 **Easy to Navigate** | New developer? Jump into the `user/` folder and you're set |
| 🔀 **Team-Friendly** | Teams can own features without stepping on each other |
| 🚢 **Microservice-Ready** | Extracting a feature into its own service? Just grab the folder! |
| 🧹 **Clean Boundaries** | Clear separation makes refactoring a breeze |

> [!NOTE]
> The `common/` package is for truly shared, cross-cutting concerns (exception handling, base DTOs, configs). Resist the urge to dump everything there — keep it lean! 🏋️

---

## <a id="ide-setup"></a>🛠️ IDE Setup <span style="float: right;">[🔝](#top)</span>

To get the most out of Micronaut's compile-time magic, your IDE needs to be in on the secret. 🤫

### IntelliJ IDEA (Recommended) 💎
1. **Enable Annotation Processing**: `Settings` > `Build, Execution, Deployment` > `Compiler` > `Annotation Processors` > Check **"Enable annotation processing"**.
2. **Install the Micronaut Plugin**: Go to `Plugins` and search for **"Micronaut"** for enhanced coding assistance and endpoint navigation.

### VS Code ⚡
1. Install the **"GraalVM Extension Pack"** which includes excellent Micronaut support.
2. Ensure you have the **"Language Support for Java"** (by Red Hat) installed.

---

## <a id="run-it"></a>▶️ Run It! <span style="float: right;">[🔝](#top)</span>

```bash
# 🐘 Using Gradle
./gradlew run
```

Once running, your app live at: `http://localhost:8080`

### <a id="dev-workflow"></a>⚡ Development Workflow <span style="float: right;">[🔝](#top)</span>

> *Save. Reload. Repeat.* 🔄

Don't manually restart your app every time you change a comma. Use Gradle's **continuous build** feature combined with Micronaut's optimized restart:

```bash
./gradlew -t run
```

The `-t` (or `--continuous`) flag tells Gradle to watch your files and recompile/restart the app automatically whenever you save. It's like magic, but with more semi-colons. ✨

### <a id="testing"></a>🧪 Testing with Flavor <span style="float: right;">[🔝](#top)</span>

Micronaut makes testing a breeze. Use `@MicronautTest` to let the framework manage the application context for your tests:

```java
@MicronautTest
class MyControllerTest {
    @Inject
    @Client("/")
    HttpClient client;

    @Test
    void testHello() {
        String response = client.toBlocking().retrieve("/hello");
        assertEquals("Hello World", response);
    }
}
```

---

## <a id="native-image"></a>🚀 Native Image (GraalVM) <span style="float: right;">[🔝](#top)</span>

> *From "Cold Start" to "Instant Heartbeat".* 🏎️

Micronaut is famous for its **GraalVM Native Image** support. You can compile your Java app into a standalone native executable that starts in milliseconds and consumes minimal memory.

```bash
# Build the native executable
./gradlew nativeCompile
```

The result is a tiny, super-fast binary in `build/native/nativeCompile/` that doesn't even need a JVM to run! Perfect for Docker, Lambda, and world domination. 🌍

---

## <a id="resources"></a>📚 Resources <span style="float: right;">[🔝](#top)</span>

### 📖 Micronaut

| Resource | Link |
|---|---|
| 📘 Micronaut Core Guide | [docs.micronaut.io/latest/guide](https://docs.micronaut.io/latest/guide/) |
| ⚙️ Configuration Reference | [docs.micronaut.io — Application Configuration](https://docs.micronaut.io/latest/guide/#config) |
| 🚀 Micronaut Launch | [micronaut.io/launch](https://micronaut.io/launch) |
| 📡 Launch API (Swagger) | [launch.micronaut.io/swagger](https://launch.micronaut.io/swagger/views/rapidoc) |
| 💬 Micronaut Discord | [micronaut.io/discord](https://micronaut.io/discord) |
| 🐛 Report Issues | [github.com/micronaut-projects](https://github.com/micronaut-projects/micronaut-core/issues) |

### 🐘 Gradle

| Resource | Link |
|---|---|
| 📦 Version Catalog | [Sharing Dependency Versions — docs.gradle.org](https://docs.gradle.org/current/userguide/platforms.html#sub:version-catalog) |
| 📝 TOML File Format | [The Version Catalog TOML File Format — docs.gradle.org](https://docs.gradle.org/current/userguide/platforms.html#sub::toml-dependencies-format) |
| 🔌 Declaring Plugin Versions | [Plugins in Version Catalogs — docs.gradle.org](https://docs.gradle.org/current/userguide/platforms.html#sec:importing-catalog-from-file) |
| 📚 Dependency Management Basics | [Dependency Management — docs.gradle.org](https://docs.gradle.org/current/userguide/dependency_management.html) |

---

## <a id="license"></a>📄 License <span style="float: right;">[🔝](#top)</span>

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Made with ☕ and ❤️ for the Micronaut community.<br/>
  <em>Now go build something amazing!</em> 🚀
</p>