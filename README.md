# Build Ship Repeat

Üreten bir topluluk için profil alanları (aylık gelir, aktif proje sayısı,
yayınlanmış projeler), referanslı davet ve ürün kanalları.

## Ne yapar

Kişi kartına üç alan ekler. Aylık gelir ve aktif proje sayısı avatara
gelindiğinde açılan küçük kartta da görünür, projeler yalnızca tam kartta.

Proje linklerine tıklayan ziyaretçi, sitesine `utm_source=buildshiprepeat&utm_medium=profile`
ile gelir (Tulpar'ın bunu destekleyen sürümlerinde); kişinin yazdığı adres değişmez.

Alanları herkes kendi profil ayarlarından doldurur. Boş bırakılan alan hiç
görünmez, yani kimse gelirini paylaşmak zorunda değil.

## Ürün kanalı

Çalışma alanı yöneticisi bir kanalın ayarlarında **Kanal tipi** olarak
**Ürün Kanalı**'nı seçer. Kanala **Ürün Künyesi** sekmesi gelir; kanal yöneticisi
ürünün bilgilerini orada doldurur:

- Ürün adı ve adresi (tıklanan link `utm_source=buildshiprepeat&utm_medium=product` taşır)
- Kısa ve uzun açıklama (markdown)
- Ürün türü, aşama, stack
- Aylık gelir (isteğe bağlı, boşsa görünmez)
- Ekran görüntüleri
- Haberler: her yeni haber kanala kart olarak duyurulur
- Kuponlar: kod, açıklama, son gün (zorunlu); "Websitesinde de göster" işaretli olmayan
  kupon yalnızca kanal üyelerine görünür, süresi geçen kupon gizlenir
- Websitesinde yayınla: açıksa ürün, şartları sağladığında oba.land'de listelenir
  (kapalıyken ürün siteye hiç gitmez). Kutunun altında neyin eksik olduğu yazar.
  Şartlar (`listingRules`): ürün kanalı yapıldıktan 14 gün sonra, aşama Beta, Yayında,
  Satıldı ya da Kapandı, son 90 günde sorumlu dışında en az 2 kişi kanala yazmış,
  sorumlu son 90 günde kanala yazmış ya da künyeyi kaydetmiş. Site aynı kuralları
  Tulpar'dan okur; kuralı değiştirmek için eklentinin yeni sürümü yeter.
- Sosyal medya hesapları: platform seçilir, kullanıcı adı yazılır (`@ali`, LinkedIn şirket
  sayfası için `company/acme`, Discord için davet kodu); tam adresi Tulpar kurar, adres
  yapıştırmak da olur. Saklanan ve siteye giden değer yine tam adres; eski kayıtlar değişmez.
  Bu, Tulpar #481 ve sonrasını ister; eski sunucuda alan eskisi gibi adres ister.

Künye kanal bilgi panelinde görünür. Bütün ürün kanalları Paneller'deki **Vitrin**'de
alfabetik sırayla listelenir; listede şart yok, kanal ürün kanalı yapıldığı gün görünür. Her kayıtta **BSR Botu** kanala neyin
değiştiğini yazar; gelir ve kupon kodları duyuruya yazılmaz.

Kanal tipi atanırken yönetici, kanal sorumlusunun kaç gün önce katıldığını görür;
14 günden yeniyse "acemilik" uyarısı çıkar (seçim engellenmez).

Gereken Tulpar özelliği: eklenti kanal tipleri (`channels:write`, `bot:post`),
Tulpar `b1567` ve sonrası; Vitrin için kanal listeleri (`directory`) olan sürüm;
1.4.0 için yayın onayı ve listeleme verisi olan sürüm (`publishField`, `noviceDays`,
`responsibleProfile`, Tulpar #435).

## Web sitesi profili

Her üye ayarlarında **Web sitesi profili** sekmesini görür: sitede adıyla görünüp
görünmeyeceği (varsayılan kapalı), sitede görünecek ad ve fotoğraf (boşsa Tulpar'daki),
kısa tanıtım ve bağlantılar. Kapalıyken üye sitede hiç yer almaz; sorumlusu olduğu
ürünlerde "Oba üyesi" yazar.

Gereken Tulpar özelliği: profil künyeleri (`capabilities.profileSheets`, `profile:write`),
Tulpar #434.

## Referanslı davet

Yönetici olmayan bir üye birini davet etmek istediğinde yöneticiden onay ister.
Standart davet mekanizması değişmez: yöneticiler davet penceresini kullanmaya devam
eder, bu yol yalnızca üyelerin referanslı davetinin önünü açar.

1. Üye bir kanalda `/davet` yazar, formu doldurur: ad, e-posta, kısa not.
2. **BSR Botu** çalışma alanının yöneticilerine özelden yazar.
3. Bir yönetici herhangi bir kanalda `/davet onayla <no>` yazar. Eklenti onun adına
   tek kullanımlık, 7 gün geçerli bir davet oluşturur; link talep eden üyeye özelden
   gider. Diğer yöneticilerin mesajı "onaylandı" olarak güncellenir.
   `/davet reddet <no> [sebep]` ile reddedilirse üye sebebiyle birlikte haber alır.
4. Davet edilen kişi linkle katılır; üyeliğinde kimin onayladığı ve kimin önerdiği
   (referans) kayıtlı kalır.

| Komut | Kim | Ne yapar |
|---|---|---|
| `/davet` | Üye | Davet talebi formunu açar |
| `/davet benim` | Herkes | Kendi taleplerini ve durumlarını gösterir |
| `/davet talepler` | Yönetici | Bekleyen talepleri listeler |
| `/davet onayla <no>` | Yönetici | Talebi onaylar, linki üyeye iletir |
| `/davet reddet <no> [sebep]` | Yönetici | Talebi reddeder |
| `/davet gecmis` | Yönetici | Son kararlar ve davet edilenin katılıp katılmadığı |

Ayar: **Bir üyenin en fazla bekleyen davet talebi** (varsayılan 3). Aynı e-posta için
aynı anda tek talep açılabilir.

Gereken Tulpar özellikleri: eklenti botu, eklenti davetleri ve konuşma bağlamı
(`bot:dm`, `invites:write`, `channels:read`, `members:read`).

## Kurulum

Eklenti [Tulpar eklenti kaydında](https://github.com/Tulpar-Chat/plugins) listeli.

**Arayüzden:** Yönetici ayarları → Eklentiler → Marketplace → **Kur**.

**Konsoldan:**

```bash
php bin/console app:plugin:install-remote dev.bsr.profile
```

Aynı komut kurulu bir sürümü güncellemek için de kullanılır; ayarlar ve
doldurulmuş alan değerleri korunur.

## Sürüm çıkarmak

`plugin.json` içindeki sürümü yükselt, etiketi at:

```bash
git tag v1.0.1 && git push --tags
```

İş akışı paketi kurar, `sha256`'sını hesaplar ve kayda eklenecek JSON girdisini
sürüm notlarına yazar. O girdiyi kayıt deposundaki `registry.json` dosyasına
ekleyip `latest` alanını güncellemek yeterli.

## Yapılandırma

Para birimi manifest'te sabit (`USD`). Topluluğun başka bir birim kullanması
gerekiyorsa `plugin.json` içindeki `currency` alanını değiştirip sürümü
yükseltmek yeterli.

## Kod yok

Bu eklenti PHP çalıştırmaz; her şey `plugin.json` içinde tarif edilmiştir.
Sunucu alanları doğrular, saklar ve isteğin diline göre biçimlendirir; web ve
mobil istemciler aynı veriyi kendi bileşenleriyle çizer.

Sözleşmenin tamamı: `docs/plugin-api.md`
