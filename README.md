# 🛠 Development Environment Setup

[![Java](https://img.shields.io/badge/Java-8-brightgreen)](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html)
[![Gradle](https://img.shields.io/badge/Gradle-7.5.1-blue)](https://gradle.org/releases/)
[![Ubuntu](https://img.shields.io/badge/OS-Ubuntu-orange)](https://ubuntu.com/)

This guide will help you set up a **development environment** with **OpenJDK 8**, and **Gradle 7.5.1** on an Ubuntu-based system.

---

## 📦 1. Install Essential Development Tools & OpenJDK 8

Update package lists and install required tools:

```bash
sudo apt update && \
sudo apt install -y openjdk-8-jdk unzip curl
```

Set `JAVA_HOME` environment variable:

```bash
echo "" >> ~/.bashrc
echo "export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-arm64" >> ~/.bashrc
source ~/.bashrc
```

✅ Verify Java installation:

```bash
java -version
```

---

## ⚙️ 2. Install and Configure Gradle 7.5.1

### Step 1: Download Gradle

```bash
wget https://services.gradle.org/distributions/gradle-7.5.1-bin.zip -P /tmp
```

### Step 2: Extract & Setup

```bash
sudo mkdir /opt/gradle
sudo unzip -d /opt/gradle /tmp/gradle-7.5.1-bin.zip
sudo ln -s /opt/gradle/gradle-7.5.1/bin/gradle /usr/bin/gradle
```

✅ Verify Gradle installation:

```bash
gradle -v
```

### Step 3: Set Gradle Environment Variables

```bash
echo "" >> ~/.bashrc
echo "export GRADLE_HOME=/opt/gradle/gradle-7.5.1" >> ~/.bashrc
echo "export PATH=\${GRADLE_HOME}/bin:\${PATH}" >> ~/.bashrc
source ~/.bashrc
```

---

## 🎯 3. Installation Checklist

* [x] Installed OpenJDK 8, unzip, and curl
* [x] Configured `JAVA_HOME`
* [x] Installed Gradle 7.5.1 and configured `GRADLE_HOME`
* [x] Verified Java and Gradle installations

---

## 💡 Tips

* Always run `source ~/.bashrc` after editing it to apply environment changes immediately.
* You can verify Gradle installation with `gradle -v` anytime.
* Make sure to use compatible JDK/Gradle versions for your projects.

---

## 📜 Full Installation Script

For convenience, you can copy and run the following script directly:

```bash
#!/bin/bash

# Update and install essential tools
sudo apt update && \
sudo apt install -y openjdk-8-jdk unzip curl

# Configure JAVA_HOME
echo "" >> ~/.bashrc
echo "export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-arm64" >> ~/.bashrc
source ~/.bashrc

# Download and install Gradle
wget https://services.gradle.org/distributions/gradle-7.5.1-bin.zip -P /tmp
sudo mkdir /opt/gradle
sudo unzip -d /opt/gradle /tmp/gradle-7.5.1-bin.zip
sudo ln -s /opt/gradle/gradle-7.5.1/bin/gradle /usr/bin/gradle

# Configure Gradle environment variables
echo "" >> ~/.bashrc
echo "export GRADLE_HOME=/opt/gradle/gradle-7.5.1" >> ~/.bashrc
echo "export PATH=\${GRADLE_HOME}/bin:\${PATH}" >> ~/.bashrc
source ~/.bashrc

# Verify installations
java -version
gradle -v
```

---

> 🚀 Now your Ubuntu system is ready for Java + Gradle development!
> Happy coding! 😎
