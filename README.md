<div align="center">

<img src="./assets/klyra-logo-white.png" alt="Klyra Security" width="88" />

# كلايرا للحماية · Klyra Security

**منظومة الحماية السيبرانية الأصلية وإدارة الشبكات لأنظمة ويندوز وأندرويد**
*Native Endpoint Protection, Code Forensics & Multi-Router Defense by **S4Tech Security Engineering***

<p>
  <a href="https://github.com/0-d3y/klyra-security/releases/latest">
    <img src="https://img.shields.io/badge/Release-v5.0.0-00D68F?style=for-the-badge&labelColor=131315" alt="Latest Release" />
  </a>
  <a href="https://github.com/0-d3y/klyra-security/releases/latest/download/Klyra-Security-Windows-Setup.exe">
    <img src="https://img.shields.io/badge/Windows_10%2F11-Download_EXE-1f2937?style=for-the-badge&logo=windows&logoColor=00D68F" alt="Download Windows" />
  </a>
  <a href="https://github.com/0-d3y/klyra-security/releases/latest/download/Klyra-Security-release.apk">
    <img src="https://img.shields.io/badge/Android_8.0+-Download_APK-1f2937?style=for-the-badge&logo=android&logoColor=00D68F" alt="Download Android" />
  </a>
  <a href="https://0-d3y.github.io/klyra-security/">
    <img src="https://img.shields.io/badge/Official_Website-Klyra_Portal-00D68F?style=for-the-badge&labelColor=131315" alt="Official Website" />
  </a>
</p>

[الموقع الرسمي](https://0-d3y.github.io/klyra-security/) · [التحميل المباشر للويندوز](https://github.com/0-d3y/klyra-security/releases/latest/download/Klyra-Security-Windows-Setup.exe) · [التحميل المباشر للأندرويد](https://github.com/0-d3y/klyra-security/releases/latest/download/Klyra-Security-release.apk) · [التحقق من SHA-256](./security/SHA256SUMS.txt)

</div>

---

## التحميل الرسمي المباشر · Official Downloads

| المنصة / Platform | الإصدار / Version | ملف التثبيت / Installer | التحقق والتوقيع / Signing & Integrity |
| :--- | :---: | :--- | :--- |
| **Windows 10 / 11 (x64)** | `v1.0.0` | [**Klyra-Security-Windows-Setup.exe**](https://github.com/0-d3y/klyra-security/releases/latest/download/Klyra-Security-Windows-Setup.exe) | Authenticode SHA-256 + DigiCert Timestamp + Uninstaller |
| **Android 8.0+ (Signed)** | `v5.0.0` | [**Klyra-Security-release.apk**](https://github.com/0-d3y/klyra-security/releases/latest/download/Klyra-Security-release.apk) | S4Tech Release Keystore (APK Signature Scheme v2 / v3) |
| **iOS (iPhone / iPad)** | `قريباً` | *Coming Soon — قريباً* | App Store Release Pipeline |

> **التحديث الفوري التلقائي (Hot-OTA Delta Sync):** يقوم تطبيق كلايرا على أندرويد وويندوز بالتحقق من [ota/manifest.json](./ota/manifest.json) أثناء شاشة التحميل، ويقوم بتنزيل **الملفات المحدّثة فقط** بعد التحقق من بصمة `SHA-256` مع ميزة التراجع التلقائي الآمن دون الحاجة لإعادة تثبيت التطبيق.

---

## أبرز القدرات التقنية · Core Defense Architecture

- **رادار فحص فوري بسرعة 60 إطار دون أي بطء (Zero-Lag 60 FPS Threat Radar):**
  فحص شامل بضغطة زر لجميع الأقراص الصلبة (`C:`, `D:`, `E:`, ...) وفلاشات **USB** وتطبيقات `EXE` وملفات **Python** والسكربتات الخبيثة مع عرض الأدلة البرمجية والأسطر المكتشفة (`Windows AMSI + Defender + Klyra Forensics`).
- **إدارة الشبكة والراوتر ومدى البث بالميجاهرتز (Native Multi-Router & RF MHz Control):**
  تحكم كامل من داخل تطبيق الويندوز والأندرويد دون فتح متصفح:
  - دعم واسع لراوترات **يمن 4G · سام 4G · عدن نت (`ZTE / Tozed`) · `Huawei HiLink` · `Tenda` · `D-Link` · `TP-Link` · `MikroTik` · `OpenWrt`**.
  - **تعديل مدى بث الشبكة وقوة الإشارة (`TX Power 30% / 65% / 100%`) وعرض القناة (`20 / 40 / 80 MHz`) وتردد `2.4 / 5 GHz` والقناة (`Ch 1–13`).**
  - طرد وحظر الأجهزة المتطفلة بضغطة زر مع **نافذة تأكيد إلزامية**، وإدارة سقف الاستهلاك الشهري (`GB`) وسرعة الإنترنت (`Mbps`).
  - **جلسات دائمة لا تنقطع + محوّل الشبكات المحفوظة المشفّرة** (Windows DPAPI / Android Keystore AES-256-GCM) مع **تنبيه فوري عند اتصال أي جهاز جديد** يوضح نوع الجهاز والـ IP والـ MAC.
- **حماية الهاتف والربط الفوري عبر QR (Android Shield & Instant QR Sync):**
  قفل التطبيقات بالبصمة مع إعادة قفل فورية لحظة الخروج، الخزنة السرية المشفّرة `AES-256`، ربط جهازين بحساب واحد عبر مسح رمز **QR** المدمج بالشعار مع مزامنة فورية للجلسات والصورة الشخصية.

---

## لقطات تطبيق الويندوز · Klyra Security for Windows

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/windows/win-scan.png" alt="Klyra Windows Full Scan Radar" width="100%" />
      <br /><strong>الرادار الفوري والفحص الشامل (60 FPS)</strong>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/windows/win-threat.png" alt="Klyra Windows Python & Code Forensics" width="100%" />
      <br /><strong>كشف ملفات Python والسكربتات الخبيثة مع الأدلة البرمجية</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/windows/win-network.png" alt="Klyra Windows Native Router Control" width="100%" />
      <br /><strong>تسجيل الدخول وإدارة الراوتر وترددات MHz والشبكات المحفوظة</strong>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/windows/win-qr.png" alt="Klyra Windows Branded QR Login" width="100%" />
      <br /><strong>الربط الفوري للكمبيوتر عبر رمز QR من الهاتف</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/windows/win-drives.png" alt="Klyra Windows Drives & USB Guard" width="100%" />
      <br /><strong>إدارة جميع الأقراص وفلاشات USB وخزنة العزل</strong>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/windows/win-settings.png" alt="Klyra Windows Settings & Uninstaller" width="100%" />
      <br /><strong>الإعدادات والحماية الفورية وأداة إلغاء التثبيت الرسمية</strong>
    </td>
  </tr>
</table>

---

## لقطات تطبيق الأندرويد · Klyra Security for Android

<table>
  <tr>
    <td align="center" width="25%">
      <img src="./screenshots/android/android-radar.png" alt="Klyra Android Live Radar" width="100%" />
      <br /><strong>الرادار الفوري</strong>
    </td>
    <td align="center" width="25%">
      <img src="./screenshots/android/android-threat.png" alt="Klyra Android Threat Detection" width="100%" />
      <br /><strong>رصد التهديدات</strong>
    </td>
    <td align="center" width="25%">
      <img src="./screenshots/android/android-alerts.png" alt="Klyra Android Alerts Center" width="100%" />
      <br /><strong>مركز التنبيهات</strong>
    </td>
    <td align="center" width="25%">
      <img src="./screenshots/android/android-splash.png" alt="Klyra Android Hot-OTA Splash" width="100%" />
      <br /><strong>شاشة التحديث الفوري</strong>
    </td>
  </tr>
</table>

---

## الأمان والتحقق من سلامة الملفات · Security & Checksum Verification

تُوقّع جميع الإصدارات الرسمية رقمياً قبل نشرها ويمكن التحقق من بصمة `SHA-256` عبر [security/SHA256SUMS.txt](./security/SHA256SUMS.txt) وشهادة التوقيع العامة [S4Tech-Klyra-CodeSigning.cer](./security/S4Tech-Klyra-CodeSigning.cer):

```powershell
# Windows PowerShell SHA-256 Verification
Get-FileHash .\Klyra-Security-Windows-Setup.exe -Algorithm SHA256
Get-AuthenticodeSignature .\Klyra-Security-Windows-Setup.exe
```

```bash
# Android APK SHA-256 Verification
sha256sum Klyra-Security-release.apk
```

---

<div align="center">

<img src="./assets/s4tech-white.png" alt="S4Tech Security Engineering" width="44" />

**Developed & Engineered by S4Tech Security Engineering**
[Official Portal](https://0-d3y.github.io/klyra-security/) · [GitHub Releases](https://github.com/0-d3y/klyra-security/releases) · [Telegram @s4tech_ye](https://t.me/s4tech_ye)

</div>
