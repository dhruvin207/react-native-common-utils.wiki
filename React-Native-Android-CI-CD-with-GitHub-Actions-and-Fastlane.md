### CI/CD Pipeline Setup for React Native with GitHub Actions and Fastlane 🚀

Welcome to the comprehensive guide for setting up a CI/CD pipeline for React Native Android apps using GitHub Actions and Fastlane. This documentation provides step-by-step instructions to automate your build and deployment processes efficiently. 🌟

## Prerequisites 🛠️

Before you start, ensure you have the following:

1. **Firebase Account**: A Firebase project for your app.
2. **Google Cloud Platform (GCP) Account**: Required to generate Firebase service account credentials.
3. **GitHub Repository**: Your source code hosted on GitHub.
4. **Firebase App Distribution Enabled**: Ensure Firebase App Distribution is enabled for your project.
5. **Secrets and Credentials**:
   - **Firebase Service Account Key**: From GCP with the Firebase Distribution Admin role.
   - **Firebase App ID**: Available in the Firebase console.
   - **Firebase Tester Group Name**: Define your tester groups in Firebase.
   - **Android Keystore Details**: Required for signing your app.

## Benefits 🎯

Setting up this CI/CD pipeline offers several advantages:

- **Automated Builds**: Trigger builds on code changes for reliable APK creation.
- **Seamless Deployment**: Deploy your app to Firebase App Distribution automatically.
- **Faster Release Cycles**: Speed up development with automated testing and deployment.
- **Reduced Errors**: Minimize manual errors with automated scripts.
- **Efficient Collaboration**: Integrate with version control and deployment platforms.

## Fastlane Installation and Initialization 📦

### 1. Install Fastlane ⬆️

Install Fastlane to manage the build and deployment process.

**Code**:
```bash
# Install Fastlane using RubyGems
gem install fastlane -NV
```

### 2. Initialize Fastlane 🔧

Set up Fastlane in your project directory.

**Code**:
```bash
# Navigate to the android directory
cd android

# Initialize Fastlane
fastlane init
```


## GitHub Actions Workflow 📄

### 1. Checkout Repository 📂

Fetch the latest code from your GitHub repository.

**Code**:
```yaml
- name: 📂 Checkout repository
  uses: actions/checkout@v4
  with:
    fetch-depth: 0
```

### 2. Setup Node.js 🌐

Set up the Node.js environment for React Native.

**Code**:
```yaml
- name: 🌐 Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: '20'
```

### 3. Install Java ☕ 

Install the Java Development Kit (JDK) for Android builds.

**Code**:
```yaml
- name: ☕ Install JAVA
  uses: actions/setup-java@v4
  with:
    distribution: 'oracle'
    java-version: 17
    cache: 'gradle'
```

### 4. Setup Android SDK Tools 🤖

Install Android SDK tools required for building Android apps.

**Code**:
```yaml
- name: 🤖 Setup Android SDK Tools
  uses: android-actions/setup-android@v3.2.1
```

### 5. Download Latest BundleTool Version 📥

Get the latest BundleTool version from GitHub.

**Code**:
```yaml
- name: 📥 Download latest BundleTool version
  run: |
    # Get the latest release version from GitHub API
    LATEST_VERSION=$(curl -s "https://api.github.com/repos/google/bundletool/releases/latest" | jq -r .tag_name)
    echo "BUNDLE_TOOL_LATEST_VERSION=${LATEST_VERSION}" >> $GITHUB_ENV
```

### 6. Check and Download BundleTool 🔍

Verify and download the latest BundleTool version if necessary.

**Code**:
```yaml
- name: 🔍 Check if BundleTool is up-to-date
  run: |
    if [ -f bundletool.jar ]; then
      CURRENT_VERSION=$(unzip -p bundletool.jar META-INF/MANIFEST.MF | grep Bundle-Version | cut -d ':' -f2-)
      if [ "${CURRENT_VERSION}" == "${{ env.BUNDLE_TOOL_LATEST_VERSION }}" ]; then
        echo "BundleTool is up-to-date"
      else
        echo "BundleTool needs to be updated"
        if [ -f "bundletool.jar" ]; then
          rm -f bundletool.jar
        fi
      fi
    fi

- name: 📥 Download BundleTool if necessary
  run: |
    if [ ! -f bundletool.jar ]; then
      wget "https://github.com/google/bundletool/releases/download/${{ env.BUNDLE_TOOL_LATEST_VERSION }}/bundletool-all-${{ env.BUNDLE_TOOL_LATEST_VERSION }}.jar" -O bundletool.jar
      pwd
      ls -ltrh
      # Make the JAR file executable
      chmod +x bundletool.jar
    fi
```

### 7. Install Fastlane ⬆️

Install Fastlane to manage the build and deployment process.

**Code**:
```yaml
- name: ⬆️ Install Fastlane
  run: |
    cd android
    bundle install
    if ! command -v fastlane &> /dev/null; then
      echo "Installing the Fastlane."
      gem install fastlane
    elif [ "$(fastlane --version)" != "$(brew info fastlane | grep 'Version:' | cut -d' ' -f2)" ]; then
      echo "Upgrading the Fastlane." 
      gem upgrade fastlane
    else
      echo "Fastlane is already installed and up-to-date."
    fi
```

### 8. Install Firebase App Distribution Plugin 🔌

Add the Firebase App Distribution plugin to Fastlane.

**Code**:
```yaml
- name: 🔌 Install Firebase app distribution plugin
  run: |
    cd android
    if ! bundle exec fastlane plugins | grep -q "firebase_app_distribution"; then
      echo "Installing the firebase_app_distribution plugin..."  
      bundle exec fastlane add_plugin firebase_app_distribution
    elif [ "$(bundle exec fastlane plugin firebase_app_distribution --version)" != "$(bundle exec fastlane plugin firebase_app_distribution --latest-version)" ]; then


      echo "Updating the Plugins..."  
      bundle exec fastlane update_plugins
    else
      echo "Firebase app distribution plugin is already installed and up-to-date."
    fi
```

### 9. Grant Execute Permission for Gradlew 🔒

Ensure that `gradlew` has execute permissions.

**Code**:
```yaml
- name: 🔒 Grant execute permission for gradlew
  run: |
    cd android
    chmod +x gradlew
```

### 10. Install Android Platform Tools 🔌

Install platform tools for Android.

**Code**:
```yaml
- name: 🔌 Install android-platform-tools
  run: |
    bundle install android-platform-tools
```

### 11. Install Dependencies 📦

Install project dependencies using npm.

**Code**:
```yaml
- name: 📦 Install dependencies 
  run: npm install
```

### 12. Set Environment Variables 🛠️

Set necessary environment variables.

**Code**:
```yaml
- name: 🛠️ Set environment variables
  run: |
    echo "ANDROID_APP_KEYSTORE_PASSWORD_BASE64=${{ secrets.ANDROID_APP_KEYSTORE_PASSWORD_BASE64 }}" >> "$GITHUB_ENV"
    echo "ANDROID_APP_KEYSTORE_ALIAS_BASE64=${{ secrets.ANDROID_APP_KEYSTORE_ALIAS_BASE64 }}" >> "$GITHUB_ENV"
    echo "ANDROID_APP_KEYSTORE_ALIAS_PASSWORD_BASE64=${{ secrets.ANDROID_APP_KEYSTORE_ALIAS_PASSWORD_BASE64 }}" >> "$GITHUB_ENV"

    echo "FIREBASE_ANDROID_APP_TESTER_GROUP=${{ secrets.FIREBASE_ANDROID_APP_TESTER_GROUP }}" >> "$GITHUB_ENV"
    echo "FIREBASE_ANDROID_APP_ID=${{ secrets.FIREBASE_ANDROID_APP_ID }}" >> "$GITHUB_ENV"

    printf '%s' "${{ secrets.SERVICE_CREDENTIALS_CONTENT_BASE64 }}" | base64 --decode > ${{ github.workspace }}/service_cred.json
    echo "SERVICE_CREDENTIALS_FILE=${{ github.workspace }}/service_cred.json" >> "$GITHUB_ENV"
  
    printf '%s' "${{ secrets.ANDROID_APP_KEYSTORE_BASE64 }}" | base64 --decode > ${{ github.workspace }}/keystore.jks
    echo "ANDROID_APP_KEYSTORE_FILE=${{ github.workspace }}/keystore.jks" >> "$GITHUB_ENV"
```

### 13. Build App 🏗️

Run the Fastlane build lane.

**Code**:
```yaml
- name: 🏗️ Build App
  run: |
    cd android
    bundle exec fastlane build
```

### 14. Deploy App 🚀

Deploy the built app to Firebase.

**Code**:
```yaml
- name: 🚀 Deploy App
  run: |
    cd android
    bundle exec fastlane deploy
```

### 15. Cache BundleTool and Bundler 🗄️

Cache BundleTool and Bundler to speed up workflows.

**Code**:
```yaml
- name: 🗄️ Cache BundleTool and Bundler
  uses: actions/cache@v4
  with:
    path: |
      ${{ github.workspace }}/bundletool.jar
    key: bundletool-cache-${{ runner.os }}
    restore-keys: bundletool-cache-${{ runner.os }}
```

## Fastlane Configuration 📂

Here's the configuration for Fastlane to build and deploy your app:

**Code** (`Fastfile`):
```ruby
# This file contains the fastlane.tools configuration
# You can find the documentation at https://docs.fastlane.tools
#
# For a list of all available actions, check out
#
#     https://docs.fastlane.tools/actions
#
# For a list of all available plugins, check out
#
#     https://docs.fastlane.tools/plugins/available-plugins
#

# Uncomment the line if you want fastlane to automatically update itself
# update_fastlane

default_platform(:android)

platform :android do
  desc "Build Release APK"
  lane :build do

    sh("echo ARTIFACT=APK >> $GITHUB_ENV")
    sh("echo BUILD_TYPE=Release >> $GITHUB_ENV")

    keystore_file = ENV["ANDROID_APP_KEYSTORE_FILE"]
    keystore_password = Base64.decode64(ENV["ANDROID_APP_KEYSTORE_PASSWORD_BASE64"])
    keystore_alias = Base64.decode64(ENV["ANDROID_APP_KEYSTORE_ALIAS_BASE64"])
    keystore_alias_password = Base64.decode64(ENV["ANDROID_APP_KEYSTORE_ALIAS_PASSWORD_BASE64"])

    gradle(
        task:"assemble",
        build_type: ENV["BUILD_TYPE"],
        properties: {
              "android.injected.signing.store.file" => keystore_file,
              "android.injected.signing.store.password" => keystore_password,
              "android.injected.signing.key.alias" => keystore_alias,
              "android.injected.signing.key.password" => keystore_alias_password
            }
      )

      build_path = lane_context[SharedValues::GRADLE_APK_OUTPUT_PATH]
      UI.important("Generated build path => #{build_path}")
      # Set the APK path as an environment variable for GitHub Actions
      sh("echo chmod +x #{build_path}")
      sh("echo BUILD_PATH=#{build_path} >> $GITHUB_ENV")

  end

  desc "🚀 Deploys the app to Firebase."
  lane :deploy do
      service_cred_file_path = ((ENV["SERVICE_CREDENTIALS_FILE"]!="") ? ENV["SERVICE_CREDENTIALS_FILE"] : "")
      firebase_app_id = ((ENV["FIREBASE_ANDROID_APP_ID"]!="") ? ENV["FIREBASE_ANDROID_APP_ID"] : "")
      firebase_app_tester_group = ((ENV["FIREBASE_ANDROID_APP_TESTER_GROUP"]!="") ? ENV["FIREBASE_ANDROID_APP_TESTER_GROUP"] : "")

      if service_cred_file_path.nil? || service_cred_file_path.empty?
        UI.error("service_cred_file_path file is not accessible")
      end

      UI.header("Validate the google account credentials.....")
      validate_play_store_json_key(
        json_key: service_cred_file_path
      )
      UI.header("🚀 Deploy to Firebase 🔥")
           release_notes=File.read('../../release_note.txt')
           firebase_app_distribution(
             app: firebase_app_id,
             groups: firebase_app_tester_group,
             release_notes: release_notes,
             service_credentials_file: service_cred_file_path,
             apk_path: ENV["BUILD_PATH"],
             android_artifact_type: ENV["ARTIFACT"],
             debug: true
           )
  end

end
```
## Conclusion 🎉

By following this guide, you have set up a robust CI/CD pipeline for your React Native Android app using GitHub Actions and Fastlane. This setup will automate your build and deployment processes, streamline your workflow, and enhance your release management. 🎉


For further customization, refer to the [GitHub Actions Documentation](https://docs.github.com/en/actions) and [Fastlane Documentation](https://docs.fastlane.tools/)

---