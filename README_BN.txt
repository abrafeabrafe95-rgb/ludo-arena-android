LUDO ARENA — ANDROID SOURCE PROJECT
===================================

এই ZIP-এ একটি আলাদা, অফলাইন Ludo Android app-এর source code আছে। এটি নিজস্ব Ludo-ধাঁচের গেম; অফিসিয়াল Ludo King-এর APK, কোড, লোগো বা গ্রাফিক্স কপি করে না।

ফিচার
-----
- 1 Player বনাম 3 CPU player
- 4 Player Pass & Play
- Dice roll, pawn movement, capture, safe squares, home lane ও win condition
- Hidden long-press feature: সাধারণ ROLL DICE বাটন 3 seconds ধরে রাখলে 6; আলাদা কোনো বাটন বা অন-স্ক্রিন indicator নেই।
- Android WebView shell; ইন্টারনেট permission প্রয়োজন নেই

APK বানানোর নিয়ম (Windows PC)
-----------------------------
1. Android Studio ইনস্টল করো।
2. ZIP extract করে Android Studio-তে File > Open দিয়ে `ludo_arena_android` folder খোলো।
3. Gradle sync শেষ হতে দাও। Android SDK Platform 35 এবং Java 17 লাগবে।
4. Build > Build Bundle(s) / APK(s) > Build APK(s) নির্বাচন করো।
5. সফল হলে APK সাধারণত `app/build/outputs/apk/debug/app-debug.apk`-এ পাওয়া যাবে।
6. নিজের ফোনে APK পাঠিয়ে Android-এর অনুমতি দিয়ে ইনস্টল করতে পারো।

গুরুত্বপূর্ণ সীমাবদ্ধতা
--------------------
- এই পরিবেশে Android SDK/Gradle নেই, তাই এখানে APK compile বা sign করা হয়নি। এটি Android Studio-তে build করার source project।
- ৩ সেকেন্ডের long-press feature শুধুমাত্র এই নিজস্ব Ludo Arena অ্যাপের লোকাল/অফলাইন গেমে কাজ করে। সাধারণ ROLL DICE বাটন চেপে রাখলে ৩ সেকেন্ড পূর্ণ হওয়ার পর ৬ আসে; আলাদা বাটন বা দৃশ্যমান indicator নেই। এটি Ludo King বা অন্য কোনো অনলাইন ম্যাচে dice ফল পরিবর্তন করে না।
- Play Store-এ প্রকাশ করতে হলে নিজের developer account, privacy/data-safety তথ্য, store listing, app signing এবং Google Play-এর বর্তমান নীতিমালা মেনে আলাদা release build করতে হবে।
