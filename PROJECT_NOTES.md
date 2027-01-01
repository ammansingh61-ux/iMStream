iMStream Pro — Project Handoff Notes


Repo & Identifiers

• App name: iMStream Pro (com.imstream.mediaplayer)
• Main repo: ammansingh61-ux/iMStream (branch main; keep Public until Amazon finishes reviewing Version Code 5, then switch to Private)
• Standalone public sample playlist repo (always Public): ammansingh61-ux/iMStream-sample
• Sample M3U URL (use for future tester posts and releases): https://raw.githubusercontent.com/ammansingh61-ux/iMStream-sample/main/sample.m3u
• Privacy policy URL: https://ammansingh61-ux.github.io/iMStream-sample/privacy.html (hosted in the public iMStream-sample repo with GitHub Pages enabled so flipping iMStream to Private won't break it)

Store Status

• Amazon Appstore: iMStream (5).apk (Version Code 5) submitted for Fire OS (Fire Tablets, Fire TV, Automotive). Category set to Photo & Video with Video Sharing checked. IAP SKU: imstream_pro_unlock ($6.99). public/AppstoreAuthenticationKey.pem is copied to android/app/src/main/assets/AppstoreAuthenticationKey.pem in .github/workflows/build.yml. Temporary debuggable true is removed.
• Google Play Closed Testing: Published on Closed testing - Alpha across 178 countries (12 opted-in testers for 14 consecutive days required).
	• Primary Google Group: https://groups.google.com/g/imstream-pro-testers (imstream-pro-testers@googlegroups.com)
	• Additional Google Groups on Closed testing - Alpha: get12testers@googlegroups.com, testers-community@googlegroups.com
	• Web opt-in: https://play.google.com/apps/testing/com.imstream.mediaplayer
	• Play Store: https://play.google.com/store/apps/details?id=com.imstream.mediaplayer
• Store listing rule: Do not mention Xtream Codes in store descriptions or screenshots.

Key Code & Build Rules

• .github/workflows/build.yml (line 37, inside multi-line run: | with 10 leading spaces): currently VITE_APP_VERSION="1.0.$GITHUB_RUN_NUMBER" npm run build. Add VITE_AMAZON_BUILD=true only when building an Amazon APK, then remove it afterward.
• Signing secret names in .github/workflows/build.yml (Build Signed AAB step env:): KEYSTORE_PASSWORD, KEY_ALIAS, KEY_PASSWORD (keep these exact names).
• src/components/TrialExpiredGate.tsx: hides the Gumroad QR code and Open Checkout in Browser button when import.meta.env.VITE_AMAZON_BUILD === 'true'; close (X) button uses !absolute top-4 right-4 for D-pad focus.
• src/components/TvNavigationRail.tsx: renders the emerald PRO pill badge when getLicenseStatus()?.isProUnlocked is true.
• src/components/SettingsView.tsx: sets autoFocus on the Activate License Key buttons when locked.
• Always bump the version code (above 5) before uploading a new .aab or .apk to either store.

Parked Updates

1. Before applying for Google Play Production (after the 14-day closed testing streak finishes), hide the Gumroad QR code and Open Checkout in Browser button in src/components/TrialExpiredGate.tsx for Google Play builds too, keeping Activate License Key visible.
2. Add saved Master Search history in localStorage (imstream_master_search_history) as a single row of pill chips across All Sections, Live TV, Movies, and Shows when the search input is empty.
3. Keep the phone screen awake during playlist updates using a wake-lock helper (paired with native Android FLAG_KEEP_SCREEN_ON) released in finally.
Recent Updates (December 31, 2026)

• src/components/MediaCatalogView.tsx: Added isMobileCategoriesOpen state (reset on mode or activePlaylist.id change) and a mobile-only (sm:hidden) Categories toggle button above the list so portrait phones get full width for titles and channels. Tapping All, Favorites, or any category auto-closes the drawer; sm: (landscape/tablet/TV) stays side-by-side.
• .github/workflows/build.yml:
	• Line 59: Added android:screenOrientation="fullSensor" to .MainActivity in AndroidManifest.xml.
	• Line 106: Updated the non-TV branch in MainActivity.java from ActivityInfo.SCREEN_ORIENTATION_UNSPECIFIED to ActivityInfo.SCREEN_ORIENTATION_FULL_SENSOR so phones rotate freely when auto-rotate is enabled while TV devices stay in SCREEN_ORIENTATION_SENSOR_LANDSCAPE.

Pending After Closed Testing & Amazon Review

• Update privacy policy URL in both Google Play Console and Amazon Appstore to the standalone public iMStream-sample GitHub Pages URL.
• Switch ammansingh61-ux/iMStream from Public to Private once Amazon finishes reviewing Version Code 5 and Google Play closed testing wraps up (keep ammansingh61-ux/iMStream-sample Public permanently).
Recent Updates (January 1, 2027)

• src/components/HomeView.tsx (lines 674, 681): Removed overflow-hidden on the EPG Live Channel Guide container (p-2, space-y-2) and applied rounded white focus rings (focus:outline-none focus:ring-2 focus:ring-white) so all four sides of the focus box show cleanly.
• src/components/MediaCatalogView.tsx:
	• Lines 666, 691: Added data-tv-channels, removed overflow-hidden, and applied rounded white focus rings to Live TV channel rows.
	• Lines 952, 962: Removed overflow-hidden on the poster card wrapper and added focus:ring-2 focus:ring-white focus:ring-offset-2 focus:ring-offset-[#0E1119] so Movies and TV Shows poster cards display a crisp white focus box.
• src/utils/tvSpatialNav.ts (lines 181–212): Scoped ArrowDown / ArrowUp inside [data-tv-channels] only when a next/previous channel exists (so pressing ArrowUp on the first channel falls through to Filter channels... / Search), and added column-aware .grid stepping so ArrowDown / ArrowUp moves smoothly across rows of Movies and TV Shows poster cards.
• src/components/VideoPlayerModal.tsx (lines 2619–2651): Updated playback keydown handling so ArrowLeft / ArrowRight seeks -10s / +10s when canSeekVod is true or switches previous/next channel on Live TV (!canSeekVod), and ArrowUp / ArrowDown switches previous/next channel without pressing OK first.
• src/services/licenseService.ts (lines 173–176): Passed { product_id: productId, license_key: licenseKey.trim() } as a plain object to CapacitorHttp.post in verifyGumroadLicenseRequest (DEFAULT_MASTER_UNLOCK_CODE remains '').
