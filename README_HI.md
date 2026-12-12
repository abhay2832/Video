# No-Link Video Downloader (Android source project)

यह Android Studio project है। इसमें अपना WebView browser है जो HTML5 video elements और page resource entries में दिखने वाले direct media URLs पहचानने की कोशिश करता है।

## APK बनाने के लिए
1. ZIP extract करें।
2. Android Studio में `NoLinkVideoDownloader` folder खोलें।
3. Gradle sync पूरा होने दें।
4. Build > Build Bundle(s) / APK(s) > Build APK(s) चुनें।
5. APK Android फोन में install करें।

## इस्तेमाल
1. ऐप खोलें और वेबसाइट address डालें।
2. वीडियो चलाएँ।
3. नीचे Detected media sources में direct media URL दिखे तो Download दबाएँ।
4. डाउनलोड Android के Downloads folder में मिलेगा।

## सीमाएँ
- यह शुरुआती prototype है, universal downloader नहीं।
- बिना URL दिखे भी कुछ HTML5 video sources और page resource URLs मिल सकते हैं।
- Blob/MSE streams, encrypted/DRM streams, कुछ cross-origin या native-player streams detect/download नहीं होंगे।
- HLS (.m3u8) और DASH (.mpd) playlist detect हो सकते हैं, लेकिन इस version में download/mux नहीं होते।
- Quality selector केवल तभी संभव है जब साइट अलग-अलग quality source उपलब्ध कराए; यह app quality invent/convert नहीं करता।
- वेबसाइट की Terms, copyright और अनुमति का पालन करें। DRM/access controls को bypass नहीं किया जाता।
- कुछ वेबसाइट WebView में काम नहीं करतीं या WebView playback रोकती हैं।
