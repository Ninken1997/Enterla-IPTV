# Enterla IPTV

[English](README.md) · **Türkçe**

Android TV / Google TV için ücretsiz, çok dilli M3U ve Xtream oynatıcısı.

**[Android TV / Google TV için indir](https://github.com/Ninken1997/Enterla-IPTV/releases/latest)** · [Samsung Tizen önizlemesi](#samsung-tizen-önizlemesi)

- **Standart APK** çoğu kullanıcı için önerilen sürümdür.
- **Açılış yardımcılı APK** aynı oynatıcıya isteğe bağlı bir otomatik açılış yardımcısı ekler. Standart sürüm cihaz açılınca başlamıyorsa bu APK'yı deneyin ve yardımcıyı Android'in erişilebilirlik ayarlarında etkinleştirin.

İki APK aynı uygulamanın seçenekleridir; yan yana kurulmazlar. Güncellerken uygulamayı kaldırmayın, kullandığınız APK çeşidinin üzerine kurun. Listeler ve ayarlar korunur.

M3U dosyası / adresi veya Xtream hesabıyla kullanılır. Kanal veya abonelik içermez. Büyük yazı, belirgin kumanda odağı, kanal paneli, film / dizi kategorileri ve cihaz uyumu ayarları sunar.

**Güncellemeler:** Ayarlar → Güncellemeler. İndirme sonrası Android'in Yükle onayı gerekir. İlk kurulumda Android, APK'yı açan uygulama için yükleme izni isteyebilir. 1.0.10 ve öncesi sürümlerden gelenler güncelleme özelliğini almak için yeni APK'yı bir kez elle kurmalıdır.

**Dil:** Android'in dili otomatik kullanılır; desteklenmeyen dillerde İngilizce açılır. Ayarlar → Dil bölümünden elle seçim yapılabilir ve tercihiniz korunur. Türkçe, İngilizce, Almanca, İspanyolca, İtalyanca, Japonca, Brezilya Portekizcesi, Rusça ve Basitleştirilmiş Çince desteklenir. Sağlayıcının kanal adları ve kategorileri değişmez.

## 1.0.19 yenilikleri

- Kumandanızda Önceki kanal tuşu varsa M3U listesinde veya aynı Xtream kategorisinde son izlediğiniz iki kanal arasında geçiş yapabilirsiniz.
- Film ve dizilerde sağ veya sol oka bir kez basınca 10 saniye atlarsınız. Basılı tuttuğunuzda ileri veya geri sarma hızlanır. Uygulamaya döndüğünüzde duraklattığınız video siz başlatana kadar bekler.
- Tam ekran kanal listesi açıkken bilgi şeridi gizlenir. Büyük yazıda kanal adları ve kumanda ipuçları ekrana daha iyi sığar.
- Xtream’de son kanala dönüş ve uzun listelerde kanal numaraları düzeltildi. Aramada I, İ, ı ve i harfleri aynı kabul edilir.
- Oynatma bilgileri ve liste açıklamaları seçtiğiniz dilde gösterilir.

## Samsung Tizen önizlemesi

**[Samsung Tizen 0.1.0 geliştirici paketini indir](https://github.com/Ninken1997/Enterla-IPTV/releases/download/v1.0.19/Enterla-IPTV-Tizen-0.1.0-INSTALL-KIT.zip)**. Pakette imzasız `.wgt` ve Türkçe kurulum kılavuzu var. Kurulum için TV'de Geliştirici Modu, Tizen Studio ve o TV'ye uygun Samsung sertifikası gerekiyor. Önizleme tarayıcıda denendi. Samsung TV'de kurulum ve yayın oynatma henüz doğrulanmadı.

## Nerede çalışır?

| Cihaz / sistem | Durum |
| --- | --- |
| Android TV / Google TV, Android 8.0 ve üzeri | Hedeflenen sistem. Xiaomi TV Stick / TV Box, NVIDIA Shield ve Android TV kullanan TV'lerde uygun APK kurulabilir. |
| Sony / TCL / Philips vb. TV | Markadan çok işletim sistemi önemlidir; cihaz Android TV / Google TV olmalıdır. |
| Samsung Tizen | Ayrı [geliştirici önizlemesi](#samsung-tizen-önizlemesi) var. |
| LG webOS | HDMI üzerinden Android TV / Google TV cihazı kullanılabilir. |
| Apple TV (tvOS), Roku | Bu Android APK doğrudan çalışmaz. |
| Android 7.1 ve daha eski | Kurulmaz; minimum Android 8.0 gerekir. |
| Telefon / tablet | TV ve kumanda için tasarlanmıştır; mobil kullanım desteği verilmez. |
| Windows / macOS / iPhone / iPad | Yerel uygulama olarak çalışmaz. |

**Doğrulanan ortamlar:** Android 9 Xiaomi Mi TV Stick üzerinde kullanım; Android 9 ve Android 16 TV emülatörlerinde hedefli testler. Bütün marka / modellerde denenmiş değildir.

**Görüntü ve ses:** 4K / 8K, HDR, codec, ses çıkışı ve DRM desteği yayın kaynağına, cihaza ve TV'ye bağlıdır. Uygulama düşük çözünürlüklü yayını 4K'ya dönüştürmez ve her biçimin her cihazda açılacağını garanti etmez.

**Otomatik açılış:** Android 9 Mi Stick'te standart sürümle doğrulanmıştır. Yeni Android TV sürümlerinde açılış yardımcılı APK ve Android erişilebilirlik izni gerekebilir; üreticinin güç / HDMI-CEC davranışı ayrıca denenmelidir.

[Sürüm geçmişi](CHANGELOG.tr.md)

[Enterla](https://www.enterla.net/) · [MemoriBox](https://www.memoribox.net/)

Bu alan Enterla IPTV'nin resmî indirme ve sürüm notları sayfasıdır.

Android sürümü oynatma için AndroidX Media3 (Apache 2.0), ses uyumluluğu için io.put / FFmpeg (Apache 2.0 / LGPL 2.1+) ve AndroidX altyapısı kullanır. Bildirimler ve tam lisans metinleri uygulamanın **Hakkında** bölümündedir. [FFmpeg ses bileşeninin kaynak ve yeniden derleme paketi](https://github.com/Ninken1997/Enterla-IPTV/releases/download/v1.0.19/FFmpeg-audio-1.11.1-1-source.tar.xz) ayrı sunulur.
