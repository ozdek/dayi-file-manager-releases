<p align="center"><img src="docs/logo.png" alt="Dayi File Manager" width="160"></p>

<h1 align="center">Dayi File Manager</h1>

<p align="center">
  <a href="https://github.com/ozdek/dayi-file-manager-releases/releases/latest/download/dayi-file-manager.apk"><b>⬇ APK indir / Download APK</b></a>
  · <a href="https://github.com/ozdek/dayi-file-manager-releases/releases/latest">Sürüm notları / Release notes</a>
  · <a href="https://ozdek.github.io/dayi-file-manager-releases/tr/">Web sitesi</a>
  · <a href="https://ozdek.github.io/dayi-file-manager-releases/">Website</a>
  · <a href="https://t.me/firetvturk">Telegram</a>
</p>

**Android TV ve Amazon Fire TV için kablosuz, iki yönlü dosya yöneticisi.** Telefona uygulama kurmanız gerekmez: TV'deki QR kodu okutun, dosyalar tarayıcıdan akar. İsterseniz aynı APK'yı telefona kurup TV'yi telefondan da yönetebilirsiniz.

**Wireless, two-way file manager for Android TV and Amazon Fire TV.** No app on your phone: scan the QR code on the TV and manage files in the browser. Install the same APK on the phone to control the TV as well.

---

## Türkçe

<p>
  <img src="docs/screenshots/tr/tv-main.png" alt="QR kod ve PIN ile TV ana ekranı" width="400">
  <img src="docs/screenshots/tr/tv-browser.png" alt="TV'deki dosya gezgini" width="400">
</p>
<p>
  <img src="docs/screenshots/tr/web.png" alt="Telefon tarayıcısında dosya yöneticisi" width="180">
</p>

### Nasıl kullanılır
1. TV'de **Dayi File Manager**'ı açın, ekranda QR kod ve 6 haneli **PIN** görünür.
2. Telefonunuzun kamerasıyla QR kodu okutun (telefon ve TV aynı Wi‑Fi ağında olmalı). Bilgisayardan girmek için TV'deki adresi açıp PIN'i yazın.
3. Tarayıcıda dosya yöneticisi açılır: TV'ye dosya yükleyin, TV'den indirin, klasör oluşturun, yeniden adlandırın, taşıyın ve silin.

### Özellikler
- 🔐 **PIN koruması:** PIN olmadan kimse bağlanamaz. Art arda 5 yanlış denemede giriş 1 dakika kilitlenir.
- 🗂 **TV'de dosya gezgini:** Yan panelden Download, dahili depolama, USB bellek ve çöp kutusu arasında geçin. Dosyalar tür ikonu, boyut ve tarihle listelenir; ada, tarihe veya boyuta göre sıralanır. Telefonlara açılacak klasörü de buradan seçersiniz (varsayılan: Download).
- 📱 **Telefon ve bilgisayar sayfası:** Sıralama, boş alan, dosya dosya yükleme yüzdesi, telefonun ayarına uyan açık ve koyu tema. **Seç** ile birden fazla dosyayı topluca taşıyın veya silin.
- ✂️ **Dosya işlemleri:** Yeni klasör, yeniden adlandırma, kopyalama, taşıma ve toplu silme.
- 🗑 **Çöp kutusu:** Silinenler 30 gün saklanır, geri yüklenebilir, sonra otomatik temizlenir.
- 📥 **Kod veya bağlantıyla indirme:** Downloader kodunu (sadece rakam girilen ayrı kutuya) ya da web adresini yazın, dosya TV'ye insin. APK'lar oradan kurulabilir. Kodu telefondan da gönderebilirsiniz.
- 🖱 **Kumandayla imleç:** Açılan web sayfasında yön tuşları imleci gezdirir, OK tıklar; reklam onayı gibi pencereleri böyle geçebilirsiniz.
- 🧹 **Önbelleği temizle:** Ana ekrandaki depolama panelinden tüm uygulamaların önbelleğini temizleyin; oturumlar, ayarlar ve dosyalar silinmez. Tam temizlik için ADB gerekir (aşağıya bakın).
- 🛠 **ADB ile kurma:** APK'ları TV'nin kendi ADB servisiyle kurun; Android bu yolla kurulan uygulamalarda erişilebilirlik gibi ayarları genellikle kısıtlamaz. Port değiştirilebilir (varsayılan 5555).
- 📲 **TV'den telefona QR:** TV'deki bir dosyanın QR'ını okutun, dosya telefona insin.
- 🕘 **Aktarım geçmişi** ve gelen dosya bildirimi.
- 🌍 **14 dil:** Türkçe, English, Español, Português, Français, Deutsch, Italiano, Русский, العربية, हिन्दी, Bahasa Indonesia, 日本語, 한국어, 中文.
- 🔄 **Uygulama içi güncelleme:** *Hakkında* penceresinden.
- Android 5.0 (API 21) ve üstü; ilk nesil Fire TV dahil. Telefon ile TV arasındaki aktarımlar yerel ağda kalır; internete yalnızca güncelleme denetimi ve sizin başlattığınız indirmeler için bağlanılır.

### Telefondan TV kontrolü
Aynı APK'yı telefonunuza da kurun. TV ayarlarında ADB hata ayıklama açık olmalıdır.
- 🎮 Kumanda, dokunmatik yüzey, oyun kolu, sesle ve yazıyla giriş
- 📦 Uygulamaları yönetme, kurma, yedekleme; gereksizleri kapatma
- 📊 TV bilgisi, performans grafikleri, ADB terminali
- 📺 Ekran görüntüsü, ekran yansıtma ve kayıt

<p>
  <img src="docs/screenshots/tr/control-remote.png" alt="Uzaktan kumanda" width="180">
  <img src="docs/screenshots/tr/control-apps.png" alt="Uygulama listesi" width="180">
  <img src="docs/screenshots/tr/control-info.png" alt="TV bilgisi" width="180">
  <img src="docs/screenshots/tr/control-tools.png" alt="Araçlar" width="180">
</p>

### Kurulum
Kaynak koddan derlemeye gerek yok, hazır APK'yı kurun:

- **Downloader uygulamasıyla (Fire TV / Android TV):** Downloader kodu **`6665613`**
- **Doğrudan bağlantı** (her sürümde aynı dosya adı, bu bağlantı hep en yeni sürümü verir):
  ```
  https://github.com/ozdek/dayi-file-manager-releases/releases/latest/download/dayi-file-manager.apk
  ```
- **adb ile:**
  ```bash
  adb install -r dayi-file-manager.apk
  ```

TV'de "bilinmeyen kaynaklardan uygulama yükle" iznini etkinleştirmeniz gerekir. Kurulumdan sonraki güncellemeleri uygulama kendisi indirip kurar (SHA-256 doğrulaması yapılır).

### Tüm dosyalara erişim
Varsayılan olarak uygulama yalnızca kendi klasörünü paylaşır. Telefonda diğer dosyaları görmek için TV'de **Tüm dosyalara erişime izin ver** düğmesine basın. Bazı TV yazılımlarında bu ekran yoktur; o zaman bilgisayardan:

```bash
adb shell appops set com.dayi.filemanager MANAGE_EXTERNAL_STORAGE allow
```

### ADB ile kurma
Bazı uygulamaları normal yolla kurunca Android erişilebilirlik gibi ayarları kısıtlar. Böyle uygulamalar için:

1. TV'nin **Geliştirici seçenekleri**'nden USB veya ağ üzerinden hata ayıklamayı açın.
2. Uygulama daha önce normal yolla kurulduysa önce kaldırın (ayarları da silinir).
3. APK'yı indirince ya da dosya menüsünden **ADB ile kur**'u seçin; TV izin sorarsa kabul edin.
4. İşiniz bitince hata ayıklamayı yeniden kapatın.

Yalnızca güvendiğiniz uygulamaları böyle kurun. Yeni Fire TV sürümleri bu yöntemi engeller; yalnızca eşleştirme kodlu kablosuz hata ayıklama sunan TV'ler henüz desteklenmez. Bu cihazlarda normal kurulumu kullanın.

### Önbellek temizleme
- **ADB açıkken:** tüm önbellekler temizlenir. TV izin sorarsa kabul edin.
- **ADB kapalıyken:** Android 8 ve üstünde neyin silineceğine Android karar verir; az yer açılabilir ya da hiç açılmayabilir. Daha eski sürümlerde **Uygulama ayarlarını aç** ile tek tek temizlersiniz.
- **Tabletlerde** hata ayıklama ayarı çoğu zaman yalnızca USB bağlantısını açar. Uygulamanın kullandığı portu açmak için cihazı bilgisayara bağlayıp aşağıdaki komutu çalıştırın (cihaz yeniden başlayınca tekrarlanmalıdır):
  ```bash
  adb tcpip 5555
  ```
- Bazı yeni Fire OS sürümleri bu bağlantıyı engeller.

### Sorun giderme
- **"Ağ bağlantısı yok" görüyorum:** TV'nin Wi‑Fi veya Ethernet'e bağlı olduğundan emin olun. Standart dışı yerel IP adresleri 0.4.1 sürümünden beri desteklenir; uygulamayı güncelleyin.
- **QR'ı okutunca açılmıyor:** Telefon ve TV aynı ağda mı? Bazı ağlar cihazları birbirinden yalıtır (istemci yalıtımı); bu ayar kapatılmalıdır.
- **İndirme sayfasındaki düğmeye basamıyorum:** 0.6.1 veya üstüne güncelleyin; imleci yön tuşlarıyla düğmenin üstüne getirip OK'e basın.
- **Tarayıcıda sayfa eski haliyle açılıyor:** Uygulamayı güncelledikten sonra sayfayı yenileyin.
- **Klasörleri görüyorum ama dosyaları göremiyorum:** Tüm dosyalara erişim izni verilmemiştir (yukarıya bakın).

---

## English

<p>
  <img src="docs/screenshots/en/tv-main.png" alt="TV main screen with QR code and PIN" width="400">
  <img src="docs/screenshots/en/tv-browser.png" alt="File browser on the TV" width="400">
</p>
<p>
  <img src="docs/screenshots/en/web.png" alt="File manager in the phone browser" width="180">
</p>

### How it works
1. Open **Dayi File Manager** on the TV. It shows a QR code and a 6-digit **PIN**.
2. Scan the QR code with your phone camera (same Wi‑Fi network). On a computer, open the address shown on the TV and type the PIN.
3. A file manager opens in the browser: upload to the TV, download from it, create folders, rename, move and delete.

### Features
- 🔐 **PIN protection:** nobody can connect without the PIN; five wrong tries lock logins for a minute.
- 🗂 **On-TV file browser:** a side panel switches between Download, internal storage, USB drives and the trash. Files show a type icon, size and date, and sort by name, date or size. You also choose the folder shared with phones here (default: Download).
- 📱 **Phone and PC page:** sorting, free space, per-file upload progress, and a light or dark theme that follows your phone. **Select** moves or deletes several files at once.
- ✂️ **File operations:** new folder, rename, copy, move and multi-select delete.
- 🗑 **Trash:** deleted items are kept for 30 days, can be restored, then removed automatically.
- 📥 **Download by code or link:** enter a Downloader code (in its own digits-only field) or a web address and the file is saved on the TV; APKs can be installed from there. You can also send the code from your phone.
- 🖱 **Remote-controlled pointer:** on web pages the arrow keys move a pointer and OK clicks, so consent pop-ups can be answered with the remote.
- 🧹 **Clear cache:** clears the cached files of all apps from the storage panel on the main screen; sign-ins, settings and files are kept. With ADB it clears everything. Without ADB, Android 8+ decides what to delete (possibly little or nothing) and older versions only open the app settings. On tablets the debugging switch often enables USB only: run `adb tcpip 5555` from a computer, again after each reboot. Some newer Fire OS versions block this.
- 🛠 **Install with ADB:** install APKs through the TV's own ADB service (port 5555 by default, changeable); Android usually does not restrict settings such as accessibility for apps installed this way. Turn on USB or network debugging first, turn it off afterwards, and only use it for apps you trust. Newer Fire TV versions block this, and pairing-code wireless debugging is not supported yet.
- 📲 **Send to phone:** scan a QR on the TV to download one TV file on your phone.
- 🕘 **Transfer history** and a notification for incoming files.
- 🌍 **14 languages**, in-app updates (*About* dialog).
- Android 5.0 (API 21) and newer, including first-generation Fire TV. Transfers between phone and TV stay on your local network; the app only goes online for update checks and downloads you start.

### Control the TV from your phone
Install the same APK on your phone. ADB debugging must be turned on in the TV settings.
- 🎮 Remote, touchpad, gamepad, voice and text typing
- 📦 Manage, install and back up apps; disable bloatware
- 📊 TV info, performance charts, ADB terminal
- 📺 Screenshots, screen mirroring and recording

<p>
  <img src="docs/screenshots/en/control-remote.png" alt="Remote control" width="180">
  <img src="docs/screenshots/en/control-apps.png" alt="App list" width="180">
  <img src="docs/screenshots/en/control-info.png" alt="TV info" width="180">
  <img src="docs/screenshots/en/control-tools.png" alt="Tools" width="180">
</p>

### Install
Download the ready-made APK: Downloader code **`6665613`**, or the link below (always the newest version), or `adb install -r dayi-file-manager.apk`:

```
https://github.com/ozdek/dayi-file-manager-releases/releases/latest/download/dayi-file-manager.apk
```

Enable "install unknown apps" on the TV. Later updates are downloaded and installed by the app itself after verifying the published SHA-256.

---

Written by **ozdek** · Telegram: [t.me/firetvturk](https://t.me/firetvturk)

This repository only hosts the compiled releases of Dayi File Manager. / Bu depo yalnızca Dayi File Manager'ın derlenmiş sürümlerini barındırır.
