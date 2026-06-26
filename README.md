# Telegram iOS Source Code Compilation Guide

We welcome all developers to use our API and source code to create applications on our platform.
There are several things we require from **all developers** for the moment.

# Creating your Telegram Application

1. [**Obtain your own api_id**](https://core.telegram.org/api/obtaining_api_id) for your application.
2. Please **do not** use the name Telegram for your app — or make sure your users understand that it is unofficial.
3. Kindly **do not** use our standard logo (white paper plane in a blue circle) as your app's logo.
3. Please study our [**security guidelines**](https://core.telegram.org/mtproto/security_guidelines) and take good care of your users' data and privacy.
4. Please remember to publish **your** code too in order to comply with the licences.

# Quick Compilation Guide

## Local Study Build

This checkout contains a local `TelegramStudy` mode for UI/code study on a real iPhone without a real Telegram login. It keeps Telegram's normal UI/animations, but bootstraps a local account and seeded chats.

What this mode does:

- Uses bundle id `com.arnavgupta.TelegramStudy`.
- Stores data in `Documents/telegram-local-container/telegram-study-test-data-v3/telegram-data` when app groups are unavailable.
- Auto-creates local account `Study User` with phone `+9996629999`.
- Seeds five contacts/chats: Maya Patel, Leo Kim, Nora Chen, Sam Rivera, Ari Singh.
- Seeds and pins group chat `Study UI Lab`.
- Forces the local study account network state online so the app does not sit on login/proxy screens.

After a fresh clone, initialize submodules and apply the local Bazel/Xcode compatibility patches:

```
git submodule update --init --recursive
git -C build-system/bazel-rules/apple_support apply ../../../docs/study-build/submodule-patches/apple_support.patch
git -C build-system/bazel-rules/rules_apple apply ../../../docs/study-build/submodule-patches/rules_apple.patch
git -C build-system/bazel-rules/rules_swift apply ../../../docs/study-build/submodule-patches/rules_swift.patch
```

Generate the Xcode project with the local configuration:

```
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
python3 build-system/Make/Make.py \
    --cacheDir="$HOME/telegram-bazel-cache" \
    generateProject \
    --configurationPath=build-system/local-simulator-configuration.json \
    --xcodeManagedCodesigning \
    --disableExtensions \
    --disableProvisioningProfiles \
    --overrideXcodeVersion
```

Build for a connected iPhone:

```
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
xcodebuild \
    -project Telegram/Telegram.xcodeproj \
    -scheme Telegram \
    -configuration Debug \
    -destination 'id=YOUR_DEVICE_UDID' \
    -allowProvisioningUpdates \
    build
```

Install and launch the built app:

```
APP="$HOME/Library/Developer/Xcode/DerivedData/Telegram-hirbhkxutgzcrldrfdmwetpharif/Build/Products/Debug-iphoneos/bazel-out/ios_arm64-dbg-ios-arm64-min13.0-ST-faee4d1e8780/bin/Telegram/Telegram.app"

DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
xcrun devicectl device install app --device YOUR_DEVICE_UDID "$APP"

DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
xcrun devicectl device process launch --device YOUR_DEVICE_UDID --terminate-existing com.arnavgupta.TelegramStudy
```

If iOS says the developer profile is not trusted after uninstalling/reinstalling, trust it on the phone:

`Settings` -> `General` -> `VPN & Device Management` -> Developer App -> Trust.

Useful verification logs:

```
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
xcrun devicectl device copy from \
    --device YOUR_DEVICE_UDID \
    --domain-type appDataContainer \
    --domain-identifier com.arnavgupta.TelegramStudy \
    --source 'Documents/telegram-local-container/telegram-study-test-data-v3/telegram-data/logs/app-logs' \
    --destination /tmp/telegram-study-logs

find /tmp/telegram-study-logs -type f -exec sh -c \
    'strings "$1" | rg "StudyAuth|seeded local study chats|AuthorizedApplicationContext|forcing local study network state online" || true' sh {} \;
```

Expected log lines include:

- `creating local study auth record`
- `creating local study account from startup`
- `seeded local study chats peers=6 contacts=5 messages=21`
- `forcing local study network state online`
- `received context Optional(TelegramUI.AuthorizedApplicationContext)`

Important implementation notes for future agents:

- Do not block app startup while creating the local account. `AppDelegate` keeps a retained `studyBootstrapDisposable` and starts `ensureLocalStudyAccount(...)` asynchronously.
- If chats exist in Postbox but do not show in the chat list, check `seedLocalStudyChats(...)`: seeded peers must be marked as contacts and inserted into root chat-list inclusion with pinning/min timestamps.
- The local seed is intentionally scoped to `com.arnavgupta.TelegramStudy` so normal Telegram builds are not affected.

## Get the Code

```
git clone --recursive -j8 https://github.com/TelegramMessenger/Telegram-iOS.git
```

## Setup Xcode

Install Xcode (directly from https://developer.apple.com/download/applications or using the App Store).

## Adjust Configuration

1. Generate a random identifier:
```
openssl rand -hex 8
```
2. Create a new Xcode project. Use `Telegram` as the Product Name. Use `org.{identifier from step 1}` as the Organization Identifier.
3. Open `Keychain Access` and navigate to `Certificates`. Locate `Apple Development: your@email.address (XXXXXXXXXX)` and double tap the certificate. Under `Details`, locate `Organizational Unit`. This is the Team ID.
4. Edit `build-system/template_minimal_development_configuration.json`. Use data from the previous steps.

## Generate an Xcode project

```
python3 build-system/Make/Make.py \
    --cacheDir="$HOME/telegram-bazel-cache" \
    generateProject \
    --configurationPath=build-system/template_minimal_development_configuration.json \
    --xcodeManagedCodesigning
```

# Advanced Compilation Guide

## Xcode

1. Copy and edit `build-system/appstore-configuration.json`.
2. Copy `build-system/fake-codesigning`. Create and download provisioning profiles, using the `profiles` folder as a reference for the entitlements.
3. Generate an Xcode project:
```
python3 build-system/Make/Make.py \
    --cacheDir="$HOME/telegram-bazel-cache" \
    generateProject \
    --configurationPath=configuration_from_step_1.json \
    --codesigningInformationPath=directory_from_step_2
```

## IPA

1. Repeat the steps from the previous section. Use distribution provisioning profiles.
2. Run:
```
python3 build-system/Make/Make.py \
    --cacheDir="$HOME/telegram-bazel-cache" \
    build \
    --configurationPath=...see previous section... \
    --codesigningInformationPath=...see previous section... \
    --buildNumber=100001 \
    --configuration=release_arm64
```

# FAQ

## Xcode is stuck at "build-request.json not updated yet"

Occasionally, you might observe the following message in your build log:
```
"/Users/xxx/Library/Developer/Xcode/DerivedData/Telegram-xxx/Build/Intermediates.noindex/XCBuildData/xxx.xcbuilddata/build-request.json" not updated yet, waiting...
```

Should this occur, simply cancel the ongoing build and initiate a new one.

## Telegram_xcodeproj: no such package 

Following a system restart, the auto-generated Xcode project might encounter a build failure accompanied by this error:
```
ERROR: Skipping '@rules_xcodeproj_generated//generator/Telegram/Telegram_xcodeproj:Telegram_xcodeproj': no such package '@rules_xcodeproj_generated//generator/Telegram/Telegram_xcodeproj': BUILD file not found in directory 'generator/Telegram/Telegram_xcodeproj' of external repository @rules_xcodeproj_generated. Add a BUILD file to a directory to mark it as a package.
```

If you encounter this issue, re-run the project generation steps in the README.


# Tips

## Codesigning is not required for simulator-only builds

Add `--disableProvisioningProfiles`:
```
python3 build-system/Make/Make.py \
    --cacheDir="$HOME/telegram-bazel-cache" \
    generateProject \
    --configurationPath=path-to-configuration.json \
    --codesigningInformationPath=path-to-provisioning-data \
    --disableProvisioningProfiles
```

## Versions

Each release is built using a specific Xcode version (see `versions.json`). The helper script checks the versions of the installed software and reports an error if they don't match the ones specified in `versions.json`. It is possible to bypass these checks:

```
python3 build-system/Make/Make.py --overrideXcodeVersion build ... # Don't check the version of Xcode
```
