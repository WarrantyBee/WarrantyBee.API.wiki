# WarrantyBee API Developer Setup

This document provides instructions for setting up the development environment for the WarrantyBee API.

## 1. Prerequisites

Before you begin, ensure you have the following software installed on your system.

### Verifying Existing Installations

You can check if you already have the required tools by running the following commands in your terminal:

- **To check for Java 21:**
  ```bash
  java -version
  ```
  If Java is installed, this command will display the version number. Ensure it is version 21 or higher.

- **To check for Git:**
  ```bash
  git --version
  ```
  If Git is installed, you will see the version number.

If either of these are not installed, you can download them from the links below:

- **Java 21:** The API is built using Java 21. You can download it from [Oracle](https://www.oracle.com/java/technologies/downloads/#java21).
- **Git:** A version control system for cloning and managing the source code. Download it from the [official Git website](https://git-scm.com/downloads).

## 2. Java Configuration

After installing Java, you may need to configure the `JAVA_HOME` environment variable and add the `bin` directory to your system's `PATH`.

### Setting the JDK Path

1.  Find the installation directory of your JDK (e.g., `C:\Program Files\Java\jdk-21`).
2.  Set the `JAVA_HOME` environment variable to this path.
3.  Append `%JAVA_HOME%\bin` to your system's `PATH` environment variable.

### Verifying the Installation

To verify that Java is installed and configured correctly, open a new command prompt or terminal and run the following commands:

```bash
java -version
```

```bash
javac -version
```

Both commands should execute and display the installed Java version.

## 3. Database Setup

The database schema and initial data must be set up before running the application. Please follow the instructions in the database repository's wiki:

[**WarrantyBee.Database Developer Setup**](https://github.com/WarrantyBee/WarrantyBee.Database/wiki/Developer%20Setup)

## 4. Getting Started

Clone the API repository to your local machine:

```bash
git clone https://github.com/WarrantyBee/WarrantyBee.API.git
cd WarrantyBee.API
```

It is recommended to work on the `develop` branch for new features or bugfixes:

```bash
git checkout develop
```

## 5. Configuration

The application relies on several environment variables for proper configuration, including database credentials, JWT settings, and credentials for external services.

To set these up automatically, download the PowerShell script [**`Setup-Dev-Env.ps1`**](https://drive.google.com/file/d/1D85RsYjDkkSNFhA98CojJtmIaTP8ah4d/view?usp=drive_link) and run it on your machine.

1. Open PowerShell **as an administrator**.
2. Execute the script using the command below (this temporarily bypasses the execution policy for this session only):

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\Setup-Dev-Env.ps1
```

## 6. IDE Setup (IntelliJ IDEA)

1.  Open IntelliJ IDEA.
2.  Select "Open" and navigate to the cloned `WarrantyBee.API` directory.
3.  IntelliJ should automatically recognize it as a Maven project and import the dependencies.

## 7. Building and Running

### Building from Command Line

You can build the project using Maven. Open Command Prompt in the project root and run:

```bash
mvnw.cmd clean install
```

This command will compile the code, run tests, and package the application into a `.jar` file in the `target` directory.

### Running from IntelliJ IDEA

- Simply click the green "Run" button next to the `main` method in `Application.java` or use the pre-configured "Run/Debug Configuration".

### Running from Command Line

- Once the project is built, you can run the application using the following command in Command Prompt (should be opened in the project root directory).

```bash
mvnw.cmd spring-boot:run
```

## 8. Verification

Once the application is running, you can verify that it is up by navigating to the status endpoint in your browser or using a tool like `curl`:

[http://localhost:8080/api/status](http://localhost:8080/api/status)

You should see a status page indicating that the API is operational. Now you are ready to make requests to the API.
