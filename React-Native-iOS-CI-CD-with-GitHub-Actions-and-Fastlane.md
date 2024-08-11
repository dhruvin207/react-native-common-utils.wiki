
This wiki page provides a comprehensive guide to setting up Continuous Integration and Continuous Deployment (CI/CD) for a React Native iOS application using GitHub Actions and Fastlane. The deployment will target **Firebase App Distribution** for beta testing.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Setting Up the Automation](#setting-up-the-automation)
  - [Step 1: GitHub Actions Workflow](#step-1-github-actions-workflow)
  - [Step 2: Fastlane Setup](#step-2-fastlane-setup)
- [Understanding the Workflow and Fastlane Configuration](#understanding-the-workflow-and-fastlane-configuration)
- [Conclusion](#conclusion)

---

## Prerequisites

Before you begin, ensure you have the following:

- **Apple Developer Account** 🍎: A user account with developer role access in the Apple Developer Console.

- **App Registration** 📝: Create an app in the Apple Developer Console.

- **GitHub Repository** 🗃️: A private or public GitHub repository to store your certificates and provisioning profiles.

- **GitHub Token** 🔑: A GitHub token that allows Fastlane to access the repository for fetching certificates and profiles.

- **Encryption Key** 🔒: A secure phrase for encrypting and decrypting certificates and profiles.

- **Firebase Account** 🔥: Create a Firebase account and set up a project for your app. Enable distribution for this app.

- **Firebase App ID and Tester Group** 🆔: Obtain your Firebase App ID and the name of the tester group for distribution.

- **GCP Service Account Key** 🗝️: Create a service account credential key from Google Cloud Platform (GCP) with Firebase Distribution Admin role.

---

## Setting Up the Automation

### Step 1: GitHub Actions Workflow

1. **Create a GitHub Actions Workflow** 📁:
   - In your GitHub repository, create a new file in the `.github/workflows` directory named `ios-ci-cd.yml`.

2. **Define the Workflow** 🗒️:
   - Use the following YAML configuration:

```yaml
name: iOS Apps CI/CD

on:
  push:
    branches:
      - dev  
jobs:
  ios-build-and-deploy:
    runs-on: self-hosted
    timeout-minutes: 30
    steps:
      - name: 📂 Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
             
      - name: 🌐 Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - name: ⬆️ Install Fastlane
        run: |
          bundle install
          brew install fastlane
 
      - name: 🔌 Install Firebase app distribution plugin
        run: |
          cd ios
          if ! bundle exec fastlane plugins | grep -q "firebase_app_distribution"; then
            echo "Installing the firebase_app_distribution plugin..."  
            bundle exec fastlane add_plugin firebase_app_distribution
          elif [ "$(bundle exec fastlane plugin firebase_app_distribution --version)" != "$(bundle exec fastlane plugin firebase_app_distribution --latest-version)" ]; then
            echo "Updating the Plugins..."  
            bundle exec fastlane update_plugins
          else
            echo "Firebase app distribution plugin is already installed and up-to-date."
          fi
    
      - name: 📦 Install dependencies
        run: |
          npm i 

      - name: 📦 Install Pods
        run: |
          cd ios
          pod install 

      - name: 🛠️ Set environment variables
        run: |
          echo "FIREBASE_APP_TESTER_GROUP=${{ secrets.FIREBASE_APP_TESTER_GROUP }}" >> "$GITHUB_ENV"
          echo "FIREBASE_IOS_APP_ID=${{ secrets.FIREBASE_IOS_APP_ID }}" >> "$GITHUB_ENV"
          echo "IOS_FASTLANE_APPLE_ID_PASSWORD=${{ secrets.IOS_FASTLANE_APPLE_ID_PASSWORD }}" >> "$GITHUB_ENV"
          echo "IOS_MATCH_KEYCHAIN_PASSWORD=${{ secrets.IOS_MATCH_KEYCHAIN_PASSWORD }}" >> "$GITHUB_ENV"
          echo "IOS_MATCH_PASSWORD=${{ secrets.IOS_MATCH_PASSWORD }}" >> "$GITHUB_ENV"
          echo "IOS_MATCH_GIT_BASIC_AUTHORIZATION_BASE64=${{ secrets.IOS_MATCH_GIT_BASIC_AUTHORIZATION_BASE64 }}" >> "$GITHUB_ENV"
          echo "IOS_MATCH_USERNAME=${{ vars.IOS_MATCH_USERNAME }}" >> "$GITHUB_ENV"
          echo "IOS_MATCH_APPLE_TEAM_ID=${{ vars.IOS_MATCH_APPLE_TEAM_ID }}" >> "$GITHUB_ENV"
          echo "IOS_MATCH_GIT_REPO_URL=${{ vars.IOS_MATCH_GIT_REPO_URL }}" >> "$GITHUB_ENV"
          
          printf '%s' "${{ secrets.SERVICE_CREDENTIALS_CONTENT_BASE64 }}" | base64 --decode > ${{ github.workspace }}/service_cred.json
          echo "SERVICE_CREDENTIALS_FILE=${{ github.workspace }}/service_cred.json" >> "$GITHUB_ENV"

      - name: 🏗️ Build App
        run: |
          cd ios
          bundle exec fastlane build

      - name: 🚀 Deploy App
        run: |
          cd ios
          bundle exec fastlane deploy
```

---

### Step 2: Fastlane Setup

1. **Install Fastlane** ⬇️:
   - Open your terminal and run the following commands on macOS:

```bash
brew install fastlane
```

2. **Initialize Fastlane in Your Project** 🏁:
   - Navigate to your project directory and run:

```bash
fastlane init
```

   - Follow the prompts to set up Fastlane.

3. **Customize Fastlane Files** 🖋️:
   - Open the `Fastfile` located in the `fastlane` directory and define your lanes:

```ruby
default_platform(:ios)

platform :ios do
  
  desc "Sync Certificates and Build the iOS IPA for Firebase distribution"
  lane :build do
      ENV['FASTLANE_PASSWORD'] = ENV['IOS_FASTLANE_APPLE_ID_PASSWORD']
      ENV['MATCH_KEYCHAIN_PASSWORD'] = ENV['IOS_MATCH_KEYCHAIN_PASSWORD']
      ENV['MATCH_PASSWORD'] = ENV['IOS_MATCH_PASSWORD']
      ENV['MATCH_GIT_BASIC_AUTHORIZATION'] = ENV['IOS_MATCH_GIT_BASIC_AUTHORIZATION_BASE64']
    
      xcode_select("/Applications/Xcode.app")
      install_pod()
      sync_certificates()
      build_ipa()
  end
  
  desc "Install Pods"
  private_lane :install_pod do
    cocoapods(
      use_bundle_exec: false
    )
  end
  
  desc "Sync certificate and profile"
  lane :sync_certificates do
       match(
          readonly: false,
          git_url: ENV['IOS_MATCH_GIT_REPO_URL'],
          git_branch: "main",
          type: "adhoc",
          app_identifier: "com.app.demo",
          username: ENV['IOS_MATCH_USERNAME'],
          team_id: ENV['IOS_MATCH_APPLE_TEAM_ID'],
          storage_mode: "git"
       )
  end
  
  desc "Build the IPA"
  private_lane :build_ipa do
          gym(
            workspace: "App.xcworkspace",
            configuration: "Release",
            scheme: "App",
            clean: true,
            export_method: "ad-hoc",
            output_name: "app.ipa",
            output_directory:"build"
          )
  end
  
  desc "Deploy the IPA file to Firebase"
  lane :deploy do
       service_cred_file_path = ENV["SERVICE_CREDENTIALS_FILE"]
       firebase_app_id = ENV["FIREBASE_IOS_APP_ID"]
       firebase_app_tester_group = ENV["FIREBASE_APP_TESTER_GROUP"]
       release_notes = File.read('../../release_note.txt')
       
       validate_play_store_json_key(
         json_key: service_cred_file_path
       )
       
       firebase_app_distribution(
         debug: true,
         app: firebase_app_id,
         groups: firebase_app_tester_group,
         release_notes: release_notes,
         service_credentials_file: service_cred_file_path,
         ipa_path: ENV["BUILD_PATH"],
         googleservice_info_plist_path: "app/GoogleService-info.plist"
       )
  end

end
```

---

## Understanding the Workflow and Fastlane Configuration

### GitHub Actions Workflow (YML file)

1. **Checkout repository** 📂: Checks out the repository code.
2. **Setup Node.js** 🌐: Sets up Node.js version 20.
3. **Install Fastlane** ⬆️: Installs Fastlane using Bundler and Homebrew.
4. **Install Firebase app distribution plugin** 🔌: Installs or updates the Firebase App Distribution plugin.
5. **Install dependencies** 📦: Installs project dependencies using npm.
6. **Install Pods** 📦: Installs CocoaPods dependencies.
7. **Set environment variables** 🛠️: Sets various environment variables using GitHub secrets.
8. **Build App** 🏗️: Builds the iOS app using Fastlane.
9. **Deploy App** 🚀: Deploys the built app to Firebase App Distribution.

### Fastlane Configuration (Fastfile)

1. **Build lane** 🏗️: Syncs certificates and builds the iOS IPA for Firebase distribution.
2. **Install Pods private lane** 📦: Installs CocoaPods dependencies.
3. **Sync certificates lane** 🔑: Syncs certificates and provisioning profiles using Match.
4. **Build IPA private lane** 🏗️: Builds the IPA file using Gym.
5. **Deploy lane** 🚀: Deploys the built IPA file to Firebase App Distribution.

---

## Conclusion

This CI/CD setup automates the build and deployment process for your React Native iOS application using GitHub Actions and Fastlane. 

- **Benefits** ✨:
  - Streamlined management of certificates and provisioning profiles.
  - Automated builds and deployments to Firebase.
  - Easy collaboration among developers through a shared repository.

