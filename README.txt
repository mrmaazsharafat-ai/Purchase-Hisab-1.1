ORDER HISAB — PrimeSoft Solutions
Powered by Maaz Sharafat

Is folder mein kya hai
-----------------------
app/src/main/assets/index.html   -> poori app (HTML)
Order-Hisab.html                 -> wahi app, browser mein seedha kholne ke liye
baqi files                       -> Android app (WebView) ka project

APK banane ke 2 tareeqe
-----------------------

TAREEQA 1: GitHub se (free, Android Studio ki zaroorat nahi)
 1. github.com par free account banayen aur naya repository banayen.
 2. Is zip ko khol kar saari files (".github" folder samet) repository mein upload karein.
    Note: ".github" folder computer ke browser se drag-drop karein, phone se mushkil hota hai.
 3. Repository mein "Actions" tab kholen -> "Build APK" -> "Run workflow".
 4. 3-5 minute baad us run ke andar "Artifacts" mein "Order-Hisab-APK" download karein.
 5. Zip khol kar app-debug.apk phone mein bhej dein aur install karein
    (phone "unknown source se install" ki ijazat maange to de dein).

TAREEQA 2: Android Studio se (computer par)
 1. Android Studio (free) install karein.
 2. File -> Open -> is folder ko chunain, Gradle sync hone dein.
 3. Build -> Build APK(s). APK app/build/outputs/apk/debug/ mein milegi.

Purana data nayi app mein
-------------------------
Purani HTML file se "Backup (JSON)" download karein. Nayi app mein Backup tab mein
backup ka text "Paste se wapas lagayen" mein paste karein.
Phone app mein "Share" dabane par backup text WhatsApp/Drive/email par bhej sakte hain.
