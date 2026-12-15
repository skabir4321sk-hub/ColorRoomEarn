# Color Room Earn — APK বিতরণের Android Studio প্রজেক্ট

## এই ZIP-এ কী আছে
- Android Studio / Kotlin / Jetpack Compose প্রজেক্ট
- রেজিস্ট্রেশন ও লগইন UI (শুধু ডেমো)
- কালার ডট গেমের UI এবং লেভেলভিত্তিক ডট সংখ্যা
- মাইনিং, ওয়ালেট, রেফারেল, গিফট কোড, লিডারবোর্ড, ক্রিয়েটর, সাপোর্ট ও সেটিংস স্ক্রিন
- `distribution/download.html`: Chrome থেকে APK ডাউনলোডের জন্য ওয়েবপেজ নমুনা

## খুব গুরুত্বপূর্ণ সীমাবদ্ধতা
এটি একটি buildable starter/demo project, সম্পূর্ণ বাস্তব-অর্থ লেনদেনের অ্যাপ নয়।
- রেজিস্ট্রেশন/লগইন ডিভাইসে নিরাপদ অ্যাকাউন্ট তৈরি করে না; কোনো সার্ভারে ডেটা যায় না।
- ডেমো কয়েনের নগদ মূল্য নেই।
- bKash/Nagad পেমেন্ট, আসল রেফারেল, অনলাইন লিডারবোর্ড, অ্যাডমিন প্যানেল, বিজ্ঞাপন যাচাই এবং AI/মানব সাপোর্ট সংযুক্ত নয়।
- এসব চালুর আগে নিরাপদ backend, database, authentication, server-side ledger, fraud checks এবং অনুমোদিত payment provider integration লাগবে।
- কোনো ব্যবহারকারীর কাছ থেকে টাকা নেওয়া বা নগদ আয়ের প্রতিশ্রুতি দেওয়ার আগে আইন, পেমেন্ট-প্রোভাইডার ও Google Play/Android নীতিমালা যাচাই করতে হবে।

## APK তৈরি
1. কম্পিউটারে Android Studio ইনস্টল করুন।
2. ZIP Extract করুন।
3. Android Studio → Open → `ColorRoomEarn` ফোল্ডার নির্বাচন করুন।
4. Gradle Sync শেষ হতে দিন। JDK 17 ব্যবহার করুন।
5. পরীক্ষার APK: **Build → Build Bundle(s) / APK(s) → Build APK(s)**।
6. APK সাধারণত `app/build/outputs/apk/debug/app-debug.apk`-এ পাওয়া যাবে।
7. বাইরের ব্যবহারকারীদের দেওয়ার জন্য debug APK নয়; **Build → Generate Signed Bundle / APK → APK** দিয়ে release keystore ব্যবহার করে signed release APK বানান। Keystore ও password নিরাপদে ব্যাকআপ রাখুন; কাউকে দেবেন না।

## Chrome দিয়ে ডাউনলোড করানো
1. Signed release APK তৈরি করুন।
2. HTTPS সমর্থিত ওয়েব হোস্টিংয়ে APK আপলোড করুন।
3. `distribution/download.html`-এর `ColorRoomEarn.apk` লিংকটি আপনার আসল APK URL দিয়ে বদলান।
4. HTML পেজটিও HTTPS ওয়েবসাইটে আপলোড করুন।
5. ব্যবহারকারী Chrome-এ ওয়েবসাইট খুলে Download চাপলে APK নামবে। Android-এ Chrome থেকে প্রথমবার ইনস্টল করার সময় “Allow from this source” অনুমতি চাইতে পারে। ব্যবহারকারীকে শুধু আপনার বিশ্বাসযোগ্য অফিসিয়াল HTTPS সাইট থেকেই APK নিতে বলুন।

## App identity পরিবর্তন
বর্তমান package/application ID: `com.colorroomearn.app`
প্রকাশের আগে নিজের স্থায়ী ID বেছে নিন। প্রকাশের পর একই অ্যাপ আপডেট করতে একই application ID এবং একই signing key রাখতে হবে।

## পরবর্তী বাস্তব উন্নয়নের জন্য
Backend API ও ডেটাবেস স্থাপন করে server-side account verification, OTP, referral validation, game result validation, wallet ledger, admin role এবং payment-provider sandbox integration যোগ করতে হবে। API secret কখনো Android অ্যাপের ভেতরে hardcode করবেন না।
