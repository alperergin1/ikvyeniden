# İKV Yeniden (Açık Kaynak Topluluk Sürümü)

> [!WARNING]
> **ACİL KURTARMA ÇAĞRISI (11 Aralık 2026):** Yaşanan teknik veri kaybı nedeniyle bu depodaki kaynak kodlar silinmiştir. Ancak bilgisayarında veya telefonunda oyunun kurulu sürümü (`.exe`, `.apk`, `.app`) bulunan topluluk üyelerinin **tersine mühendislik (reverse engineering)** yöntemleriyle derlenmiş dosyalardan kodları ve varlıkları kurtarabileceğine inanıyoruz.

> [!NOTE]
> **Tam Özgürlük ve Tersine Mühendislik İzni:** Bu proje herkesin özgürce kullanabileceği, değiştirebileceği ve dağıtabileceği tam açık kaynaklı ([MIT Lisansı](LICENSE.md)) bir oyundur. Kurulu istemci dosyalarının kaynak koda dönüştürülmesi (decompile), incelenmesi ve yeniden derlenmesi herkes için tamamen serbesttir.

**Windows (64-bit), Android (64-bit) ve macOS** platformları arasında çapraz oynanış (cross-platform) sunan, topluluk tarafından geliştirilen özgür ve açık kaynaklı bir MMORPG projesidir.

---

## 🛠️ Kod Kurtarma Sürecine Nasıl Katılabilirsiniz?

Bilgisayarınızda veya mobil cihazınızda **İKV Yeniden** hâlâ kuruluysa lütfen oyun klasörünü silmeyin ve aşağıdaki adımlarla kod tabanını yeniden inşa etmemize yardımcı olun:

### 1. Nelere İhtiyacımız Var?
* **İstemci Kodları (Scripts):** Sınıf yetenekleri, arayüz (UI) mantığı, ağ (network) paket yapıları ve karakter kontrol kodları.
* **Oyun Varlıkları (Assets):** Harita verileri, 3D modeller, dokular ve ses dosyaları.
* **Kurulum Dosyaları:** Elinizde duran kurulum paketleri (`.zip`, `.exe`, `.apk`).

### 2. Önerilen Tersine Mühendislik Araçları
Oyun dosyalarının yapısına göre aşağıdaki açık kaynaklı araçlarla kaynak kodları ayrıştırabilirsiniz:
* **Unity / .NET Tabanlı Dosyalar İçin:** `ILSpy`, `dnSpy` (C# DLL dosyalarını kaynak koda çevirmek için) ve `AssetRipper` (sahneleri ve varlıkları dışa aktarmak için).
* **Godot Tabanlı Dosyalar İçin:** `GDRE Tools` (Godot Reverse Engineering Tools - `.pck` paketlerini açmak için).
* **Android (`.apk`) İçin:** `JADX` veya `APKTool`.

### 3. Kurtarılan Kodları Gönderme
1. Bu depoyu kendi hesabınıza **Fork**'layın.
2. Ayrıştırdığınız kodları veya dosyaları düzenli bir klasör yapısıyla deponuza yükleyin.
3. Ana depoya bir **Pull Request (PR)** gönderin veya elinizdeki dosyaları paylaşmak için **Issues** sekmesinden yeni bir konu açın.

---

## 🌟 Kurtarılması Hedeflenen Temel Sistemler

* **Çapraz Platform Ağ Altyapısı:** Windows, Android ve macOS istemcilerinin sunucuyla haberleşme protokolü.
* **Sınıf ve Yetenek Sistemi:** Savaşçı, Büyücü ve Şifacı sınıfları ile 1–29 seviye mekanikleri.
* **Bölgeler ve Boss Yapay Zekâsı:** Eminönü, Mısır Çarşısı, Antrepo, Labirent, Topkapı, Kadim Lahit Mahzeni, Çöl ve Cin Tünelleri haritaları ile 20 boss davranışı.
* **Ekonomi ve Sosyal Sistemler:** Oyuncu pazarı, balıkçılık ve eşya toplayan pet mekanikleri.

---

## 📄 Lisans

Bu projenin tüm kaynak kodları ve içerikleri [MIT Lisansı](LICENSE.md) ile lisanslanmıştır. Herkes bu projeyi dilediği gibi kopyalayabilir, değiştirebilir, kendi sunucusunu kurabilir ve geliştirebilir.
