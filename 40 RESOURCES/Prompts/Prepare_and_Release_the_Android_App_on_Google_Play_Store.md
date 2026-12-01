

# Task: Prepare and Release the Android App on Google Play Store (First-Time Release)

I need to publish this Android application on the Google Play Store for the first time. Guide me through the complete release process, from inspecting the existing project to generating a properly signed Android App Bundle (AAB) and uploading it to Google Play Console.

Before making any changes, inspect the existing project structure, Android configuration, Gradle files, app manifest, dependencies, signing configuration, and current build setup.

Do not blindly modify existing configurations. First understand the project and identify what is already configured and what is missing.

## 1. Android Project Audit

Inspect and verify:

- Application ID / package name.
    
- `versionCode` and `versionName`.
    
- Minimum SDK and target SDK.
    
- Android Gradle Plugin and Gradle versions.
    
- Release build configuration.
    
- Existing signing configurations.
    
- Manifest permissions, including permissions introduced through dependencies.
    
- Whether debug and release builds are configured correctly.
    
- Whether the app is ready for a production release.
    

Identify any issues that could prevent Google Play submission.

## 2. Generate a New Release Keystore

Since this is the first release, I need to understand whether a new upload keystore should be generated.

If no suitable existing keystore is configured:

1. Guide me through generating a new Android release keystore using `keytool`.
    
2. Explain each parameter:
    
    - Keystore filename and location.
        
    - Alias.
        
    - Keystore password.
        
    - Key password.
        
    - Validity period.
        
3. Explain the difference between an upload key and a Google Play App Signing key.
    
4. Configure the release signing process securely.
    

**Security requirements:**

- Never hardcode passwords in source code.
    
- Do not commit keystore files or passwords to Git.
    
- Use `key.properties` or environment variables.
    
- Add sensitive files to `.gitignore`.
    
- Do not expose passwords in terminal logs or generated documentation.
    
- Explain how to securely back up the keystore and credentials.
    

Do not generate or overwrite any existing keystore without checking with me first.

## 3. Google Play App Signing

Explain and guide me through Google Play App Signing.

Clarify:

- Whether Google Play generates and manages the app signing key.
    
- Whether I should upload an AAB signed with my own upload key.
    
- What happens if I lose my upload keystore.
    
- Why the upload key and app signing key are different.
    
- What I should select during the first-time Play Console release.
    

## 4. Photo and Video Permission Compliance

We previously encountered Google Play warnings regarding broad photo/video permissions.

The application only allows users to:

- Select applicant images.
    
- Open downloaded PDF documents.
    

Dependencies had introduced unnecessary media/storage permissions through the merged Android manifest.

We addressed this by:

- Using Android's system Photo Picker for image selection.
    
- Removing unnecessary broad storage and media permissions from the merged manifest.
    

Please verify the current implementation.

Requirements:

- Prefer Android's system Photo Picker.
    
- Do not request `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, or broad storage permissions unless technically necessary.
    
- Inspect the merged release manifest, not just the source manifest.
    
- Check whether any third-party dependency reintroduces restricted permissions.
    
- Verify that PDF opening works without unnecessary storage permissions.
    
- Do not break existing image-selection or PDF functionality.
    

If Google Play Console requests a photo/video permission declaration, help me prepare a truthful explanation within its 250-character limit. Do not claim that the application accesses the user's entire photo library if it only uses the system picker.

## 5. Generate the Production AAB

Once all checks are complete:

- Configure the release build.
    
- Ensure the correct production application ID.
    
- Set the appropriate version code and version name.
    
- Build the release Android App Bundle (`.aab`).
    
- Confirm that the build completes successfully.
    
- Identify the exact output location of the AAB.
    

Do not upload a debug build or APK when an AAB is required.

## 6. Verify AAB Signature

This is particularly important.

Show me how to independently verify that the generated `.aab` is correctly signed using the intended upload keystore.

Use appropriate Android tools such as:

- `jarsigner -verify -verbose -certs`
    
- `keytool -list -v`
    
- SHA-256 certificate fingerprint comparison.
    

Verify:

1. The AAB has a valid signature.
    
2. The signing certificate belongs to the intended upload keystore.
    
3. The certificate SHA-256 fingerprint matches the keystore certificate.
    
4. The AAB is not signed with the debug certificate.
    
5. The AAB has the correct package/application ID and version information.
    

Provide the exact Windows PowerShell commands where applicable.

Explain how I can distinguish a successfully signed bundle from an unsigned or incorrectly signed bundle.

## 7. Google Play Console First-Time Release Guide

After the AAB is ready and verified, guide me through Google Play Console:

1. Create the application.
    
2. Select application name, default language, and app/game category.
    
3. Configure app details.
    
4. Complete the App Access declaration.
    
5. Complete Ads declaration.
    
6. Complete Data Safety.
    
7. Complete content rating questionnaire.
    
8. Configure target audience.
    
9. Complete photo/video permission declarations if applicable.
    
10. Upload the signed AAB.
    
11. Configure the initial release.
    
12. Review warnings and errors.
    
13. Submit for Google Play review.
    

Explain which information I need to provide manually rather than making assumptions.

## 8. Important Working Instructions

- Work with the existing project; do not recreate the Android application.
    
- Do not make unnecessary changes to working functionality.
    
- Do not change package name or application ID without explicit approval.
    
- Do not remove permissions without verifying their usage.
    
- Do not overwrite existing signing credentials.
    
- Do not upload or publish anything automatically.
    
- Stop and ask for confirmation before irreversible actions.
    
- If something is already correctly configured, leave it unchanged.
    
- Explain every important change and why it is required.
    

## Expected Final Deliverables

At the end, provide:

1. Android release readiness report.
    
2. Keystore generation instructions and secure storage recommendations.
    
3. Updated release signing configuration, if required.
    
4. Verified production `.aab` file.
    
5. Signature verification results and SHA-256 fingerprint.
    
6. Merged manifest permission audit.
    
7. Google Play Console submission checklist.
    
8. Any remaining issues that require manual action.
    

**My objective:** Successfully generate a production-ready, correctly signed Android App Bundle for the application's first Google Play Store release, while ensuring compliance with Google Play's photo/video permission policies.

Start with the project audit. Do not jump directly into generating the keystore or building the application.