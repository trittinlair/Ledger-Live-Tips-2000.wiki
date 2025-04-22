## Introduction

Biometric authentication adds a crucial security layer to your Ledger Live mobile experience, combining the ironclad protection of hardware wallets with the convenience of fingerprint or facial recognition. This guide covers everything from setup to advanced troubleshooting for both iOS and Android versions.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXf7akWkJ_W2ydMNlRTKtJVqe8NIEVQSOixSC6-ybbIoBjNgDSKouHlLWvVlKEPpqvG72wWosfSntg48QFV9PcL7ayeU--U0MClL54DC1iQVbnfBygAqTqbUN7KLGkbqWNNquImzXzIbmVwlDA8row?key=KCBuz2Gs4d37_rSKEpR7IIN9)



**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)


## 1. Supported Biometric Methods

### By Platform

| Authentication Type        | iOS                  | Android              |
| -------------------------- | -------------------- | -------------------- |
| Face ID/Facial Recognition | ✅                    | ✅ (Device-dependent) |
| Touch ID/Fingerprint       | ✅ (Pre-2020 iPhones) | ✅                    |
| Iris Scanning              | ❌                    | ✅ (Samsung devices)  |
| Under-Display Fingerprint  | ❌                    | ✅                    |

Note: Android implementation varies by manufacturer and security chip capabilities.

## 2. Setup Process Step-by-Step

### Initial Activation

1. Open Ledger Live mobile app
2. Navigate to Settings > Security
3. Select “Enable Biometric Authentication”
4. Choose your preferred method:
   * iOS: Face ID or Touch ID
   * Android: Fingerprint/Face Unlock
5. Complete system biometric enrollment if not already set up

### Configuration Options

* Unlock Sensitivity: Adjust recognition strictness
* Fallback to PIN: Set 6-digit backup code
* Timeout Settings: 30sec to 5min auto-lock

## 3. How Biometrics Work With Hardware Security

### Security Architecture

* Biometrics never replace device PIN
* Acts as secondary app-layer protection
* Authentication occurs in:
  * iOS Secure Enclave
  * Android Trusted Execution Environment
* No biometric data stored by Ledger

### Transaction Flow

1. Initiate send request
2. Biometric prompt appears
3. Successful auth triggers hardware verification
4. Mandatory device button confirmation

## 4. Use Cases & Best Practices

### When Biometrics Shine

* Quick portfolio checks
* Frequent small transactions
* Public space usage
* Shared device situations

### When to Disable Temporarily

* Crossing international borders
* Device service/repairs
* Suspected malware exposure

## 5. Troubleshooting Guide

### Common Issues & Fixes

| Problem            | iOS Solution              | Android Solution           |
| ------------------ | ------------------------- | -------------------------- |
| Failed recognition | Retrain Face ID           | Re-register fingerprint    |
| Greyed-out option  | Check OS permissions      | Enable in device settings  |
| Battery drain      | Disable “Attention Aware” | Turn off always-on scanner |
| Security warnings  | Update iOS                | Patch Android security     |

### Advanced Troubleshooting

* Biometric database reset
* Trusted Places/Devices configuration
* Sensor calibration tools (manufacturer apps)

## 6. Security Considerations

### Protection Limits

* Doesn’t replace device PIN
* Won’t prevent physical theft attacks
* No protection against approved transactions

### Enhanced Configurations

* Multi-factor combos (Biometric + PIN)
* Transaction amount thresholds
* Session duration limits

## 7. Platform-Specific Features

### iOS Advantages

* Unified biometric API
* Attention detection (eyes open requirement)
* Automated security updates

### Android Strengths

* Per-app biometric permissions
* Hardware-backed keystore
* Custom timeout settings

## 8. Alternative When Biometrics Fail

1. Standard PIN fallback
2. Hardware wallet button confirmation
3. Desktop authorization
4. Emergency recovery phrase

## Conclusion

Biometric authentication in Ledger Live mobile delivers:
✔ Frictionless secure access
✔ Hardware-backed verification
✔ Platform-optimized implementations

While convenient, remember:

* Biometrics are secondary to device PIN
* Always verify transactions on hardware screen
* Regularly update both app and OS

Your crypto security now moves at the speed of your fingerprint – without compromising the uncompromising protection Ledger devices provide.