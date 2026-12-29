---
name: imstream-release
description: Release rules, store constraints, and build flags for iMStream Pro (com.imstream.mediaplayer) on Amazon Appstore, Google Play, and direct APK builds. Use when editing build workflows, checkout visibility, store metadata, or version codes.
---

iMStream Pro Release Rules

• Package ID: com.imstream.mediaplayer. Always bump the version code above 5 before uploading a new .aab or .apk to either store.
• Store descriptions and screenshots must never mention Xtream Codes.
• Standalone public repo ammansingh61-ux/iMStream-sample stays Public permanently and hosts:
	• Sample M3U: https://raw.githubusercontent.com/ammansingh61-ux/iMStream-sample/main/sample.m3u
	• Privacy policy: https://ammansingh61-ux.github.io/iMStream-sample/privacy.html
• Checkout visibility in src/components/TrialExpiredGate.tsx: isAmazonBuild evaluates import.meta.env.VITE_DIRECT_APK_BUILD !== 'true', so Amazon Appstore and Google Play builds hide the Gumroad QR code and checkout button by default while keeping the Activate License Key box visible. Only set VITE_DIRECT_APK_BUILD=true on line 37 of .github/workflows/build.yml when building a direct APK (APKPure, APKMirror, GitHub Releases).
• Keep the existing signing secret names (KEYSTORE_PASSWORD, KEY_ALIAS, KEY_PASSWORD) in .github/workflows/build.yml.
• Keep edits minimal and mobile-friendly (one clean change at a time).
