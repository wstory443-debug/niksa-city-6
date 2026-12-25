# NIKSA CITY 6 – मोबाइल से APK Build

यह ZIP Capacitor wrapper और GitHub Actions workflow के साथ है। इससे Android मोबाइल के Chrome ब्राउज़र से cloud पर **debug APK** बनवाया जा सकता है। यह ZIP खुद APK नहीं है।

## मोबाइल से APK बनाने के स्टेप

1. ZIP डाउनलोड करके Android में Files/Downloads में रखें।
2. Chrome में https://github.com खोलें और अकाउंट में sign in करें।
3. `+` > `New repository` चुनें। Repository name `niksa-city-6` रखें, **Public** या **Private** चुनें और Create repository दबाएं।
4. Repository में `Add file` > `Upload files` चुनें। ZIP को पहले फोन के File Manager से extract करें। Extract हुए `niksa_city6_android` फ़ोल्डर के **अंदर की सभी चीजें** (package.json, www, capacitor.config.json, .github सहित) upload करें। पूरा parent folder दोबारा nesting में upload न करें।
5. नीचे `Commit changes` दबाएं और branch का नाम `main` रखें।
6. Repository के `Actions` tab में `Build NIKSA CITY 6 APK` workflow दिखेगा। अगर पहली बार GitHub Actions enable करने को कहे, तो enable करें।
7. Workflow run पूरा होने तक प्रतीक्षा करें। हरा check आने पर run खोलें। नीचे `Artifacts` में `NIKSA-CITY-6-debug-APK` डाउनलोड करें।
8. ZIP artifact को फोन में extract करें। `app-debug.apk` खोलकर install करें। Android पूछे तो इस स्रोत से install की अनुमति दें।

## जरूरी बातें
- यह **debug/test APK** है, Play Store पर सीधे upload करने वाली signed release नहीं। Play Store के लिए अलग signed **AAB** और Play App Signing/upload key चाहिए।
- GitHub Actions cloud build के लिए GitHub account और Actions usage limits लागू हो सकते हैं।
- गेम में Three.js CDN है, इसलिए अभी इंटरनेट कनेक्शन चाहिए।
- APK को अपने फोन पर टेस्ट करें: controls, touch camera, shops, NPCs, car, sound, pause/resume और performance।
- पहली बार build fail हो तो Actions run खोलकर लाल error की आखिरी lines साझा करें; उसी के अनुसार fix करेंगे।
