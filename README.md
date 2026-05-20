# NammaMela – Android Application

A modern Android application built using **Kotlin** and **Jetpack Compose**.
NammaMela is designed to provide a smooth, scalable, and user-friendly mobile experience with modern Android development practices.

---

# 📱 Features

* Modern Android UI using Jetpack Compose
* Material Design based interface
* Kotlin-based architecture
* Responsive and smooth navigation
* Scalable project structure
* Android Studio support
* Easy customization and extension

---

# 🛠️ Tech Stack

* **Language:** Kotlin
* **UI Framework:** Jetpack Compose
* **IDE:** Android Studio
* **Build System:** Gradle
* **Architecture:** Modern Android Architecture Components

---

# 📂 Project Structure

```plaintext
NammaMela/
│
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/nammamela/app/
│   │   │   ├── res/
│   │   │   └── AndroidManifest.xml
│   │
│   ├── build.gradle
│
├── gradle/
├── build.gradle
├── settings.gradle
└── README.md
```

---

# 🚀 Getting Started

## Prerequisites

Before running the project, make sure you have:

* Android Studio (latest version recommended)
* JDK 17 or above
* Android SDK installed
* Gradle support enabled

---

# 🔧 Installation

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/NammaMela.git
```

## 2. Open in Android Studio

* Open Android Studio
* Select **Open Project**
* Choose the cloned `NammaMela` folder

## 3. Sync Gradle

Allow Android Studio to download dependencies and sync Gradle files.

## 4. Run the Application

* Connect an Android device or start an emulator
* Click the **Run ▶** button

---

# 📦 Application Configuration

The application is configured in `AndroidManifest.xml`.

```xml
<application
    android:allowBackup="true"
    android:icon="@mipmap/ic_launcher"
    android:label="@string/app_name"
    android:roundIcon="@mipmap/ic_launcher_round"
    android:supportsRtl="true"
    android:theme="@style/Theme.NammaMela">
```

Main launcher activity:

```xml
<activity
    android:name=".MainActivity"
    android:exported="true">
```

---

# 🎨 App Icon

The launcher icons are configured as:

```xml
android:icon="@mipmap/ic_launcher"
android:roundIcon="@mipmap/ic_launcher_round"
```

You can replace these icons inside:

```plaintext
app/src/main/res/mipmap-*/
```

---

# 📸 Screenshots

Add application screenshots here.

```plaintext
screenshots/
```

Example:

```markdown
![Home Screen](screenshots/home.png)
```

---

# 🤝 Contributing

Contributions are welcome.

## Steps

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Added new feature"
```

4. Push to GitHub

```bash
git push origin feature-name
```

5. Open a Pull Request

---

# 👨‍💻 Developer

Developed with ❤️ using Kotlin and Jetpack Compose.

---

# ⭐ Support

If you like this project, consider giving it a star on GitHub.
