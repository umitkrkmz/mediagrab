# Microsoft Store listing — MediaGrab

The text pasted into Partner Center (MediaGrab → Store listings, Properties,
Submission options). Kept here so the next submission starts from the last
one. Rules that shaped it (Store Policies 7.20):

- **10.1.1** — the title is just "MediaGrab": no descriptive words, no other
  product's name.
- **10.1.3** — at most 7 search terms, relevant, no prices, no other
  products' names (so no "YouTube" / "yt-dlp" here).
- Site names are kept out of the short description and features too; the
  description says "1700+ sites" and links the open-source engine by URL.
- Every claim must hold for the **Store build**: no in-app yt-dlp updates,
  no Docker install.

---

## Properties

| Field | Value |
|---|---|
| Category | Photo & video (subcategory: none) |
| Privacy policy URL | https://github.com/umitkrkmz/mediagrab/blob/master/docs/PRIVACY.md |
| Website | https://github.com/umitkrkmz/mediagrab |
| Support contact | https://github.com/umitkrkmz/mediagrab/blob/master/SUPPORT.md (not the issue form: certification testers have no GitHub account) |
| System requirements | Windows 10 version 2004 (19041) or later, x64; about 450 MB of disk space; an internet connection |

## Pricing and availability

- Base price: **$4.99** tier, all markets.
- Turkey: **₺100** (market-specific price; Partner Center TRY prices go in steps of ₺5, so ₺99 isn't possible). Optional launch sale: ₺70 for the first month.
- No free trial (enforcing it would need a Store license check in the app).

## Submission options — restricted capability (runFullTrust, ≤ 500 karakter)

> MediaGrab is a Win32 desktop app. It runs a local Python server and opens the default browser. It uses runFullTrust to launch bundled FFmpeg for media processing and bundled Deno for JavaScript challenges, show a Windows notification area icon, and save downloads to a user-selected folder. It runs as the current user without requesting administrator privileges.

## Additional Testing Info — Notes for Certification

```
MediaGrab 2.5.4 updates the bundled download engine to yt-dlp 2026.12.06 and its JavaScript helper to yt-dlp-ejs 0.9.0. Fresh installs need no account or sign-in. An internet connection is required to resolve and download media.

1. Launch MediaGrab from Start. It opens the default browser when the local server starts. If needed, select Open MediaGrab from the notification area icon.
2. Paste https://www.youtube.com/watch?v=YE7VzlLtp-4 (Big Buck Bunny by Blender, CC BY) into the URL field and click Resolve.
3. Under Audio, click M4A to start the download. Wait for it to finish and open History to confirm the file appears. The default folder is Downloads\MediaGrab.

To exit, choose Quit MediaGrab from the notification area icon. Updates to the bundled components are delivered through Microsoft Store.
```

---

## Türkçe (tr-tr)

**Kısa açıklama** (≤ 270 karakter)

> Video ve müziklerinizi 1700'den fazla siteden indirin, düzenli bir kişisel arşivde toplayın. Kalite ve biçimi siz seçin; çalma listeleri, altyazılar ve kanal takibi dahil. Her şey kendi bilgisayarınızda: hesap yok, reklam yok, telemetri yok.

**Açıklama**

```
MediaGrab, internetteki videoları ve müzikleri kendi bilgisayarınıza indirip düzenli bir kişisel arşiv kurmanızı sağlar. 1700'den fazla siteyle çalışır: video platformları, müzik ve podcast servisleri, sosyal medya, arşiv siteleri.

Bağlantıyı yapıştırın, kaliteyi seçin, indirin. Gerisini MediaGrab halleder:

• Video: mevcut her çözünürlük, sesle birleştirilmiş MP4.
• Ses: kayıpsız Opus / M4A ya da her cihazda çalan MP3; kapak resmi ve etiketler dosyaya işlenir.
• Çalma listeleri: listeyi açın, istediğiniz aralığı tek tıkla kuyruğa ekleyin.
• Altyazılar ve metin dökümleri: videoyla aynı adla kaydedilir, oynatıcılar otomatik tanır.
• Kanal takibi: takip ettiğiniz kanallarda yeni içerik çıktığında haber verir ya da kendiliğinden indirir.
• Düzenli arşiv: her indirme kanal adına göre kendi klasörüne; başlık, kaynak bağlantısı ve açıklama yanındaki bilgi dosyasında.
• Geçmiş ve istatistikler: arayın, kanala ve türe göre süzün, dosyanın gerçek çözünürlüğünü ve kodeklerini görün.
• Yerleşik oynatıcı: dosyayı uygulamanın içinden izleyin ya da dinleyin.
• Telefondan kullanım: Uzaktan Erişim'i açın, aynı ağdaki telefonunuzun tarayıcısından QR kodla bağlanın.
• Güvenli indirme: yarıda kalan ya da iptal edilen bir yeniden indirme, eski dosyanıza dokunmaz; disk dolacaksa indirme baştan reddedilir.
• Türkçe ve İngilizce arayüz, açık ve koyu tema.

Gizliliğiniz sizde: hesap yok, reklam yok, telemetri yok. İndirdikleriniz, ayarlarınız ve geçmişiniz bilgisayarınızda kalır. MediaGrab'ın kendi sunucusu yoktur.

Açık kaynak: MediaGrab GPL-3.0 lisanslı açık kaynak bir projedir ve kaynak kodu GitHub'da herkese açıktır (github.com/umitkrkmz/mediagrab). Store sürümü aynı uygulamadır; tek tıkla kurulur, güncellemeleri Store'dan kendiliğinden gelir. Satın alarak projenin gelişmesine destek olursunuz.

Lütfen yalnızca indirme hakkınız olan içerikleri indirin ve sitelerin kullanım koşullarına uyun.

Ekran görüntülerindeki filmler: Big Buck Bunny, Sintel, Tears of Steel, Spring, Agent 327, Cosmos Laundromat — © Blender Foundation, CC BY 3.0 / 4.0, studio.blender.org
```

**Bu sürümdeki yenilikler**

> İndirme motoru ve sitelere erişimde kullandığı yardımcı bileşen güncellendi.

**Ürün özellikleri** (en fazla 20, her biri ≤ 200 karakter)

1. 1700'den fazla siteden video ve müzik indirme
2. MP4 video, her çözünürlükte; Opus, M4A veya MP3 ses
3. Kapak resmi ve etiketleriyle müzik dosyaları
4. Çalma listesinden tek tıkla toplu indirme
5. Altyazı ve metin dökümü indirme
6. Kanal takibi: yeni içerikte bildirim ya da otomatik indirme
7. Kanala göre klasörlere ayrılan düzenli arşiv
8. Aranabilir indirme geçmişi ve istatistikler
9. Yerleşik video ve ses oynatıcı
10. Aynı ağdaki telefondan QR kodla kullanım
11. Hesap yok, reklam yok, telemetri yok
12. Açık kaynak (GPL-3.0)

**Arama terimleri** (en fazla 7)

1. video indirici
2. müzik indirici
3. mp3 dönüştürücü
4. video downloader
5. music downloader
6. playlist downloader
7. medya arşivi

**Telif hakkı ve marka bilgisi**

> © 2026 umitkrkmz. MediaGrab, GPL-3.0-or-later lisanslı açık kaynak yazılımdır.

**Ek lisans koşulları**

> Bu uygulama GNU General Public License v3.0 (veya sonrası) ile lisanslanmıştır: https://github.com/umitkrkmz/mediagrab/blob/master/LICENSE — İçerdiği üçüncü taraf bileşenlerin (Python, ffmpeg, Deno, yt-dlp ve diğerleri) lisansları uygulama klasöründeki THIRD-PARTY-NOTICES.txt dosyasındadır.

---

## English (en-us)

**Short description** (≤ 270 characters)

> Download video and music from 1700+ sites into a tidy personal archive. Pick the quality and format; playlists, subtitles and channel following included. Everything stays on your own PC: no account, no ads, no telemetry.

**Description**

```
MediaGrab downloads video and music from the internet to your own computer and keeps them in a tidy personal archive. It works with 1700+ sites: video platforms, music and podcast services, social media, archive sites.

Paste a link, pick a quality, download. MediaGrab takes care of the rest:

• Video: every available resolution, merged with audio into an MP4.
• Audio: lossless Opus / M4A or MP3 that plays everywhere; cover art and tags written into the file.
• Playlists: open the list and queue any range with one click.
• Subtitles and transcripts: saved under the same name as the video, so players pick them up on their own.
• Channel following: get notified when a channel you follow posts something new, or have it downloaded automatically.
• An organized archive: each download goes into its channel's own folder, with title, source link and description in an info file next to it.
• History and statistics: search, filter by channel and type, see a file's actual resolution and codecs.
• Built-in player: watch or listen without leaving the app.
• Use it from your phone: turn on Remote Access and connect from your phone's browser on the same network with a QR code.
• Safe downloads: a cancelled or failed re-download never touches your existing file, and a download is refused up front if the disk would run out.
• Turkish and English interface, light and dark theme.

Your privacy stays yours: no account, no ads, no telemetry. Your downloads, settings and history stay on your computer. MediaGrab has no server of its own.

Open source: MediaGrab is an open-source project under GPL-3.0, with its source code public on GitHub (github.com/umitkrkmz/mediagrab). The Store version is the same app, installed with one click and updated automatically through the Store. Buying it supports the project.

Please download only content you have the right to download, and respect each site's terms of use.

Films shown in the screenshots: Big Buck Bunny, Sintel, Tears of Steel, Spring, Agent 327, Cosmos Laundromat — © Blender Foundation, CC BY 3.0 / 4.0, studio.blender.org
```

**What's new in this version**

> Updated the download engine and the component it uses to access media sites.

**Product features** (up to 20, each ≤ 200 characters)

1. Download video and music from 1700+ sites
2. MP4 video at any resolution; Opus, M4A or MP3 audio
3. Music files with cover art and tags
4. One-click bulk download from playlists
5. Subtitle and transcript downloads
6. Channel following: notify or auto-download new uploads
7. Tidy archive, sorted into folders by channel
8. Searchable download history and statistics
9. Built-in video and audio player
10. Use it from your phone on the same network via QR code
11. No account, no ads, no telemetry
12. Open source (GPL-3.0)

**Search terms** (up to 7)

1. video downloader
2. music downloader
3. mp3 converter
4. playlist downloader
5. media archive
6. video indirici
7. müzik indirici

**Copyright and trademark info**

> © 2026 umitkrkmz. MediaGrab is open-source software licensed under GPL-3.0-or-later.

**Additional license terms**

> This app is licensed under the GNU General Public License v3.0 (or later): https://github.com/umitkrkmz/mediagrab/blob/master/LICENSE — Licenses of the third-party components it includes (Python, ffmpeg, Deno, yt-dlp and others) are in THIRD-PARTY-NOTICES.txt in the app folder.

---

## Images

| Item | Size | Status |
|---|---|---|
| Screenshots (per language) | 1920×1080 PNG, 6 each: home with a resolved video, download panel, history cards, item page + player, statistics, light theme list | taken 2026-11-07 (`build/store-assets/shots`, not in git) |
| 1:1 box art (Store logo) | 1080×1080 PNG | done (`build/store-assets/box-1080x1080.png`) |
| 2:3 poster art | 720×1080 PNG | done (`build/store-assets/poster-720x1080.png`) |

Screenshot rule: **no copyrighted thumbnails or channel logos.** The current set uses only Blender Foundation open movies (CC BY, credited at the end of both descriptions), taken from an isolated copy (own data + download folder, `MEDIAGRAB_DATA_DIR`) with headless Edge at exactly 1920×1080 and no browser extensions. No channel page (its avatar would be a brand logo), no Supported Sites page (brand logos).
