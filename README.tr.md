# Kerosene v0.15.0-alpha

[English](README.md) | **Türkçe**

<p align="center">
  <img src="https://github.com/user-attachments/assets/eb4a60bf-39e7-4843-a749-6da4acd803c0" alt="Kerosene.gg" width="55%">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/aadce566-5bf6-4934-87b0-90f92bcfca14" alt="Kerosene menüsü: Ana Menü, Tümünde Ara, Favoriler, Silah Ver ve Eşya Oluşturucu" width="100%">
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=_8GTZNQ_laI"><b>▶ Tanıtım videosunu izle</b></a>
</p>

<p align="center"><b>ViceHook</b> üzerine kurulu, <b>GTA VI</b> için ücretsiz, açık kaynaklı bir hikâye modu menüsü.</p>

<p align="center">
  <b><a href="https://kerosene.gg/download/">İndir</a></b> · <a href="https://kerosene.gg">kerosene.gg</a> · <a href="https://kerosene.gg/docs/">Belgeler</a> · <b>Kaynak:</b> <a href="https://github.com/ACDevkit/Kerosene">GitHub</a> (yansı: <a href="https://git.kerosene.gg/ACDevKit/Kerosene">git.kerosene.gg</a>)
</p>

<p align="center">
  <b>Topluluk:</b> <a href="https://discord.gg/sDN7XhsYy7">Discord</a> · <a href="https://fluxer.gg/FzUNNmdM">Fluxer</a> · <a href="https://www.youtube.com/@GetKerosene">YouTube</a> · <a href="https://x.com/KEROSENEGG">X</a>
</p>

## Hangi dosyayı indirmeliyim?

Kerosene, GTA VI 1.0.2.1 (Xbox Series sürümü) üzerinde çalışır. Oynadığın emülatöre uygun zip'i seç:

| Oynadığın emülatör | İndirilecek dosya |
|---|---|
| **larp** ve çatalları (GIMZZY'nin sürümü, larp-amd, larp-more-better, Nerr, MiniXS, LarpCity, bandaid), **Vodka**, **vodka-rdna**, **SHADDER** | [kerosene.gg/download](https://kerosene.gg/download/) adresindeki `Kerosene-<version>-larp.zip` |
| **VIctory**, **foxhound**, **Ocean Drive**, **darner** | [`Kerosene-<version>-victory-darner.zip`](https://kerosene.gg/download/victory-darner) |
| **DarlingLucia** | İkisinden biri |

Emin değil misin? İkisinden birini indirip `install.bat` dosyasını çalıştır: oyununu bulur, yanlış zip ise sana söyler.

Her sürümün tüm değişiklikleri, katkı verenlerle birlikte ve eski sürümler: [değişiklik günlüğü](CHANGELOG.md).

## Kurulum ve güncelleme

**Yeni: [Kerosene Installer](https://github.com/ACDevkit/Kerosene-Installer/releases/latest)**, Kerosene'i senin için kuran ve güncelleyen bir uygulama. Nerr 7, SHADDER 12 veya DarlingLucia'da şimdilik zip'i kullan: uygulama bunları henüz tanımıyor. Zip ile:

1. Emülatörüne uygun zip'i indir ve İndirilenler gibi herhangi bir yere çıkar.
2. **`install.bat`** dosyasına çift tıkla. **1**'e basarak oyununu buldur ya da **2**'ye basıp emülatörünün `.exe`
   dosyasını sürükleyip bırak (`vodka.exe`, `larp.exe`, `victory.exe`, `darner.exe`, `Shadder.exe`...). Değiştirdiği
   dosyaların yedeğini alır ve yönetici hakkı gerektirmez.
3. Oyunu başlat ve menü tuşuna bas:

| Emülatör | Menü tuşu |
|---|---|
| larp ve çatalları, Vodka, vodka-rdna, SHADDER | **F4** |
| Nerr | Nerr 7'de **F11**, eskilerde **F5** |
| darner | **F6** |
| VIctory, foxhound, Ocean Drive | **F7** |
| DarlingLucia | **F9** |
| Herhangi bir emülatör, kolla | **RB + yön tuşu sol** (R1 + sol) |

**Güncellemek için:** oyunu kapat ve `Kerosene` klasöründeki **`update.bat`** dosyasına çift tıkla. Ayarların, kayıtlı
kıyafetlerin, araçların ve silahların korunur.

**Linux'ta** (Wine, Proton, Steam Deck): aynı zip'leri kullan, **`bash install.sh`** ve sonradan **`bash update.sh`**
komutunu çalıştır.

Elle kurulum, hangi `.exe` dosyasını sürükleyeceğin ve sorun giderme: [kurulum belgeleri](https://kerosene.gg/docs/#install)
ya da zip içindeki `INSTALL.txt` ([release/INSTALL.txt](release/INSTALL.txt); larp ve çatalları için:
[release/INSTALL-larp.txt](release/INSTALL-larp.txt)). Mod klasöründe Kerosene'in yalnızca **bir** kopyasını tut.

## Özellikler

- **Oyuncu:** Tanrı Modu, can yenilenmesi, zırh, tüketilebilirler, Asla Aç Kalma, Ragdoll Yok, Araçtan Fırlama Yok, 5 kata kadar Koşu Hızı,
  İç Mekânda Depar, Patlayıcı İnişli Süper Zıplama, Sınırsız Odak, Temizlen, görünmezlik, aranma seviyesi (6 yıldıza kadar,
  kilitlenebilir), Şüphe, Suç Profili, Antrenman Seviyeleri, İlişki, Karakter Değiştirme, Noclip, Birinci Şahıs,
  nakit ve BuckMe
- **Model Değiştirici:** 2.540 NPC'den herhangi biri ol, aralarında 304 hayvan (saldırma, zıplama, çağırma ve uçma
  kontrolleriyle); Görünümüne Bürün, En Yakın NPC Olarak Oyna veya Kopyala, Kayıtlı NPC'ler, Kayıtlı Karakter
  Görünümleri, Karakteri Geri Yükle
- **Gardırop:** Jason, Lucia ve her NPC için oyunun 6.311 parçalık tüm kataloğu, ayrıca 10.001 NPC parçası (polis,
  SWAT ve askerî teçhizat, tuhaf maskeler, hayvan kostümleri); birebir kaydedilen kıyafetler, kayıtta kalan
  değişiklikler, Hepsini Gardıroba Ekle, Karakter Görünümleri, Her Şeyi Çıkar, Vücut Katmanları, Vücut Şekli (EXP) ve Vücut Taslakları, Yalnızca Giysiler kıyafetleri, Hep Ayakkabısız
- **Silahlar:** 130 silahın tamamı ve 130 benzersiz varyantı, resimleriyle; Silahları Özelleştir (her parça, yüzey
  işlemi, renk ve kamuflaj; istatistikler ve oyunun kendi hazır ayarlarıyla); Kayıtlı Silahlar ve Ekipman Setleri
  (her biri 200, birebir kaydedilir); Saçılma Yok ve Geri Tepme Yok, sınırsız mermi, Nişan Yardımı, patlayıcı ve
  yakıcı mermiler, tek vuruşta öldürme
- **Araçlar:** 327 modelin tamamı gerçek adlarıyla, her biri oyundan gelen resmiyle, her sürüm ve hazır ayar
  (polis, taksi, cankurtaran...); her yuva, parça ve jant stiliyle bir Modifiye Dükkânı; Jantlar ve Lastikler, Kayıtlı
  Araçlar (200'e kadar), Fren Gücü, onarım ve performans, Hep Temiz, özel boya, nitro, Polis Sireni, KERO Radio, Otomatik Sürüş, Sürüş Ayarı,
  Plakam, Zemin Tutuşu, Araç Zıplaması, yakıt ve anahtarlar. **Aktarma ve Ses:** manuel vites ve debriyaj, kalkış kontrolü, çekiş ve denge
  kontrolü, egzoz patlamaları ve burble, bir devir saati
- **Oluşturucu:** araçlar, NPC'ler ve seni takip edip senin için savaşan korumalar ve Korumaları İyileştir; Hash ile Oluştur: oyundaki her şeyi
  hash'i ya da adıyla oluştur; Eşya Oluşturucu'nun 1.627 eşyası (STAKS kartları, hazineler, dergiler, kitaplar,
  değerli eşyalar, hikâye eşyaları)
- **Işınlanma:** hedef noktasına veya adlandırılmış 1.414 yere, kayıtlı noktalara, koordinatlara ve geri alma; her
  zaman yere iner
- **Dünya:** zaman ve her hava türü, yağan kar (EXP), Oyun Havasını Düzelt, Yasak Bölge Yok (EXP), Alanı Temizle,
  Haritayı Aç, En Yakın Kasa Dairesini Aç, trafik ve NPC yoğunluğu, ayaklanmalar, yerçekimi
- **Görev:** Başarısız Olunca Otomatik Atla, Ara Sahneleri Atla, Görevi Zorla Başarısız Kıl (EXP)
- **Yönetmen araçları:** ekran görüntüleri, serbest kamera, Hayalet Gözlemci, Temiz Kayıt Modu, ağır çekim, hız göstergesi, ESP ve mini
  harita işaretleri, 1.424 animasyon, NPC İnceleme
- **Spooner:** nesneleri, araçları ve NPC'leri serbest kameradan yerleştir, sürükle, döndür, dondur ve iliştir; yaklaşık
  4.800 nesnenin ve her araç ile NPC'nin bulunduğu aramalı bir tarayıcı; kolla da çalışır
- **Kum Havuzu:** Hortum, Kara Delik ve Araç Silahı'ndan Süper Yumruk, Telekinezi, Meteor Yağmuru ve Zombi Modu'na
  kadar 24 oyuncak
- **Menü:** Tümünde Ara (menüdeki her şeyi yazarak bul), Favoriler, Seçenekleri Hatırla, Tuş Atamaları, klavyede veya
  kolda kısayol tuşları, 11 dil, temalar, eklentiler, Atölye, Tanılama Günlüğünü Dışa Aktar ve Kerosene'i Sıfırla

Her özellik ve durumu: [docs/FEATURES.md](docs/FEATURES.md) ve [kerosene.gg](https://kerosene.gg/#status).
Rozet yok = oyunda denetlendi; **EXP** = oyunda henüz doğrulanmamış oyun fonksiyonları üzerine kuruldu (Ayarlar >
Deneysel Seçenekler bunları kilitleyebilir); **N/A** = 1.0.2.1'de bunun için henüz oyun fonksiyonu yok.
*Ayarlar > Gelişmiş > Tanılama* bunları canlı olarak denetler.

## Diller

English, 简体中文, 한국어, Français, Deutsch, Italiano, Polski, Español (Latinoamérica), Português (Brasil), Русский ve
Türkçe. **Ayarlar > Dil**'den birini seç, sonra eklentileri yeniden yükle. Yeni sürümlerin bazı metinleri
bir süre İngilizce görünebilir. Eşya, silah, araç ve giysi adları, Kerosene'in sahip olduğu her dilde oyunun kendi adlarıdır; kişi ve yer
adları İngilizce kalır. Çeviri yapmak veya düzeltmek için: [docs/TRANSLATING.md](docs/TRANSLATING.md).

## Kontroller

| | Klavye | Kol (Xbox / PlayStation) |
|---|---|---|
| Aç / kapat | emülatörünün tuşu (bkz. Kurulum)* | RB + yön tuşu sol (R1 + sol)* |
| Gez / değeri değiştir | Ok tuşları (veya Num 8 2 4 6) | yön tuşları |
| Seç / Geri | Enter (Num 5) / Backspace veya - (Num 0) | A / B (çarpı / daire) |
| Tümünde Ara / Favoriler | herhangi bir sayfada / = herhangi bir satırda (sayfa için Shift+=) | Ana Menü > Tümünde Ara / Favoriler |
| Noclip ve serbest kamera | WASD; Space veya E yukarı, Ctrl veya Q aşağı; Shift hızlı, Alt yavaş; Noclip'te . daha hızlı, , daha yavaş | analog çubuklar ve tetikler |
| Ekran Görüntüsü Al | Ayarlar > Kısayol Tuşları'nda bir tuş seçene kadar yok | aynısı |
| Kısayol tuşları ve Tuş Atamaları | seçtiğin tuşlar* | seçtiğin bir ya da iki düğme* |

\* Bunları **Ayarlar > Kısayol Tuşları** altından değiştir (eklentilerin kendi tuşları: **Ayarlar > Kısayol Tuşları >
Eklenti Kısayol Tuşları**). Varsayılan tuşlar emülatörünün kendi tuşlarından kaçınır. Tam liste ve Spooner'ın
kontrolleri: [kısayol tuşu belgeleri](https://kerosene.gg/docs/#hotkeys). Xbox, PlayStation ve Switch Pro kolları USB
veya Bluetooth üzerinden hiçbir şey kurmadan çalışır; menü açıkken WASD yine de sürmeye devam eder.

## Atölye, temalar ve eklentiler

- **Atölye:** Ana Menü > Atölye, temaları ve eklentileri [kerosene.gg/workshop](https://kerosene.gg/workshop/)
  adresinden kurar ve günceller. Her dosya, kerosene.gg'nin imzaladığı bir listeye göre denetlenir ve eklenti
  ayarların güncellemelerde korunur. Oraya bir şey koymak için: [docs/WORKSHOP.md](docs/WORKSHOP.md).
- **Temalar:** Ayarlar > Görünüş > Tema altından birini seç, Tema Stüdyosu'nda kendin yap ya da elle bir `.ini` yaz
  ([tema kılavuzu](https://kerosene.gg/docs/themes/), ayrıca `Kerosene\themes\README.txt`).
- **Eklentiler:** sayfa ekleyen, bir şeyler oluşturan, ekrana çizim yapan ve kısayol tuşları olan eklentiler. Eklentinin
  `.asi` dosyasını `Kerosene.asi`'nin yanına bırak ya da Atölye'den kur; yalnızca güvendiğin eklentileri kur. Bir eklenti
  yazmak tek bir C başlık dosyası ve iki fonksiyon gerektirir. **Eklentiler > Eklenti Ayrıntıları** her birinin neyi değiştirdiğini gösterir. 0.15.0'dan beri bir eklentinin Kerosene üzerinden değiştirdiği şeyler eklenti durduğunda geri alınır; oluşturduğu şeyler ve ayarladığı plakalar kalır. Yapımcılar için: [eklenti kılavuzu](https://kerosene.gg/docs/addons/),
  [docs/ADDONS.md](docs/ADDONS.md) ve `examples\`, burada **[Street Race](examples/street-race/README.md)** eklenti API'si 1.4 ile yapılmış eksiksiz bir oyundur (eklenti API'si [NaVAWU](https://github.com/NaVAWU) tarafından, #30;
  oluşturma [Kyuhl](https://github.com/Kyuhl) tarafından, #102).

## Kaynaktan derleme

**C++ ile masaüstü geliştirme** iş yüküyle Visual Studio 2022 veya daha yenisini (ya da Build Tools'u) kur ve
`build.bat` dosyasına çift tıkla: `build\Kerosene.asi` dosyasını üretir (ViceHook SDK'sı `sdk\vicehook` içindedir).
`release.bat`, iki zip'i ve SHA-256 listesini `dist\` klasörüne çıkarır. Linux veya macOS'ta `make`, aynı
`Kerosene.asi` dosyasını clang-cl ve [xwin](https://github.com/Jake-Shadle/xwin) ile derler (saucecode'un #118'i).
İlk derleme, Aktarma ve Ses'in kullandığı sabitlenmiş SafetyHook 0.7.0 kaynak zip'ini indirir (hash'i denetlenir;
çevrimdışı derlemek için `build\` içine koy). Kod düzeni ve araştırma notları: [docs/DEVELOPING.md](docs/DEVELOPING.md).

## Katkı verenler

- [ViceHook](https://github.com/0x000NULL/vicehook) (MIT): Kerosene'in üzerinde çalıştığı script hook (zip'lerle birlikte gelir).
- ScriptHook VI'ın GTA VI NativeDB'si (CC BY 4.0): native adları. ViceViewerVI / OpenVI-CE ad listesi (MIT): model
  adları. [vicerpf](https://github.com/0x000NULL/vicerpf) (Ethan Aldrich, MIT): veri scriptlerinin arkasındaki arşiv aracı.
- Ahmet Dedeler'in [bcpack-rs](https://github.com/Ahmet-Dedeler/bcpack-rs) projesi (MIT OR Apache-2.0): Araç
  Resimleri'nin arkasındaki, oyunun resim deposunu okuyucu (`src/ttpf.cpp` bunun bir C++ portudur), Microsoft'un
  [silicon-rans](https://github.com/microsoft/silicon-rans) (MIT) rANS tablolarıyla birlikte.
- gtadb.org ve katkı verenlerin [GTA VI Landmarks Data](https://map.gtadb.org) (CC BY 4.0) verisi: `locations.txt`
  içindeki konumlar (yeniden biçimlendirildi, bölgeler ve kategoriler eklendi).
- cursey'in [SafetyHook](https://github.com/cursey/safetyhook) projesi (BSL-1.0), [Zydis](https://github.com/zyantific/zydis)
  ve [Zycore](https://github.com/zyantific/zycore-c) ile birlikte (MIT): Aktarma ve Ses'in oyun geri çağrıları.
- viper-community'nin [VIper Manual Transmission](https://github.com/viper-mods/mod-manual-transmission) projesi
  (GPL-3.0-or-later): Aktarma ve Ses'in vitesinin, debriyajının, kamyon donanımının ve egzozunun dayandığı araştırma
  (Kerosene'de bu projeden hiçbir kod yoktur); istek, ayar ve oyun testi için bobinson'a teşekkür eder.
- Kod, araştırma, çeviri ve hata raporu gönderen herkes: **[docs/CREDITS.md](docs/CREDITS.md)**. Teşekkürler.

`release\THIRD-PARTY.txt` dosyasında ayrıntılar ve lisanslar var. Kerosene, Rockstar Games veya Take-Two ile bağlantılı
değildir. Yalnızca hikâye modu içindir ve çevrimiçi oyuna asla dokunmaz. Bu depo oyun arşivi ya da
çalıştırılabilir dosya içermez. Eşya, silah, araç, kişi ve giysi adları ile kimlikleri oyundan okundu; `tools/`
içindeki scriptler senin kendi kopyanı okur.

## Lisans

Kerosene, MIT lisanslıdır (`LICENSE`), telif hakkı (c) 2026 ACDevkit ve Kerosene katkı verenleri. Resmî kaynak
[github.com/ACDevkit/Kerosene](https://github.com/ACDevkit/Kerosene) adresindedir
([git.kerosene.gg/ACDevKit/Kerosene](https://git.kerosene.gg/ACDevKit/Kerosene) adresinde yansılanır), resmî site ise
[kerosene.gg](https://kerosene.gg). Çatallar ve yeniden derlemeler MIT koşullarıyla memnuniyetle karşılanır:
`LICENSE` içindeki telif hakkı ve izin bildirimini, ayrıca yukarıdaki ve `release\THIRD-PARTY.txt` içindeki üçüncü
taraf atıflarını koru; bunların kendi koşulları vardır (NativeDB ve yer işaretleri verisi CC BY 4.0 kapsamında atıf
gerektirir). Üçüncü taraf parçalar kendi lisanslarını korur.
