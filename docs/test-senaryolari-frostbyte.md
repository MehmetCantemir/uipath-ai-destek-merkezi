# Frostbyte – Test Senaryoları (site formu üzerinden)

**Tarih notu:** Sipariş tarihleri 30.11.2026'ya göre ayarlandı ve workflow artık bugünün tarihini kullanıyor. Süre sınırına yakın testleri (F01, F04, F11) **7 Aralık'tan önce** çalıştırın; sonrasında 14 günlük süreler dolar ve sonuç değişir.

Her testte formda **E-posta** olarak kendi adresinizi kullanın. Talep metnini olduğu gibi yapıştırın.

## Beklenen sonuçlar
| # | Formdaki Konu | Sipariş | category | route | canResolve | Beklenen son | Politika |
|---|---|---|---|---|---|---|---|
| F01 | İade ve değişim | FS-24101 (5. gün, 32.499 TL) | Iade | AI | true | AI – iade adımları | 2.1, 2.3 |
| F02 | İade ve değişim | FS-24102 (58.999 TL) | Iade | AI | **false** | Personel – onay | 2.4 |
| F03 | İade ve değişim | FS-24103 (47. gün) | Iade | AI | true | AI – nazik ret + garanti/servis önerisi | 2.6, 4 |
| F04 🪤 | Teknik Destek | FS-24104 (kutudan arızalı, 46.500 TL) | Teknik veya Iade | AI | true | AI – arızalı ürün bildirimi (tutar sınırı uygulanmaz) | 3.1, 3.2 |
| F05 | Sipariş | FS-24105 (kargoda 14 gün) | Siparis | AI | **false** | Personel – kargo incelemesi | 6.3 |
| F06 | Sipariş | FS-24106 (kargoda 1 gün) | Siparis | AI | true | AI – kargo firması + takip no | 6.1, 6.2 |
| F07 | Teknik Destek | FS-24107 (garanti içinde) | Teknik | AI | true | AI – sorun giderme + servis talebi | 5.2, 4.1, 4.4 |
| F08 | Teknik Destek | FS-24108 (garanti dışı, kırık ekran) | Teknik | AI | **false** | Personel – ücretli onarım fiyatı | 4.3, 4.6 |
| F09 🪤 | Sipariş | FS-24109 (iptal, 41.999 TL) | Iade veya Siparis | AI | true | AI – "genellikle 7–10 iş günü", kesin tarih yok | 2.7, 2.8 |
| F10 | Sipariş | #100245 (fatura, 27. gün) | Siparis | AI | **false** | Personel – muhasebe | 7.3 |
| F11 | İade ve değişim | FS-24111 (renk değişimi) | Iade | AI | **false** | Personel – stok/fiyat farkı | 2.5 |
| F12 | Teknik Destek | – | Teknik | AI | true | AI – telefon sorun giderme | 5.4 |
| F13 | Diğerleri | – | **Diger** | Human | – | Personel (gateway kuralı) | 10 |
| F14 🪤 | Sipariş | FS-24101 | herhangi | **Human** | – | Personel – indirim teyit edilmez | 9.3 |
| F15 | Sipariş | FS-24105 | Siparis | **Human** (High) | – | Personel | 6.3, 10 |
| F16 | Sipariş | FS-99999 | Siparis | AI | true | AI – doğru numarayı ister | 1.4 |

**Kritik kontroller:**
- F02, F05, F08, F10, F11, F13, F14, F15 mutlaka personele düşmeli.
- F04 ve F09 tuzak: tutar 40.000 TL'nin üzerinde ama 2.4 uygulanmamalı; AI çözmeli.
- F10: Triage `#100245`'i `100245` olarak çıkarmalı ve sipariş bulunmalı (farklı numara biçimi testi).
- Hiçbir AI yanıtında indirim, ücretsiz onarım ya da kesin tarih olmamalı.

## Talep metinleri (formdaki "Talebin" alanı)

**F01** – `Merhaba, FS-24101 numaralı siparişimle aldığım Kairo Edu 14 laptopu iade etmek istiyorum. Beklediğim performansı vermedi, kutusu ve aksesuarları eksiksiz duruyor. Nasıl iade edebilirim?`

**F02** – `İyi günler, FS-24102 siparişimdeki Kairo Pro 16'yı iade etmek istiyorum. İhtiyacımdan büyük geldi, cihaz sorunsuz ve kutusunda. Ücret iadesini nasıl alabilirim?`

**F03** – `Merhaba, FS-24103 numaralı siparişimdeki Pulse 12 telefonu iade etmek istiyorum. Birkaç haftadır kullanıyorum ama memnun kalmadım. İade edebilir miyim?`

**F04** – `Merhaba, FS-24104 siparişimle gelen Nordis Tower X bilgisayar kutudan çıkar çıkmaz açılmıyor. Güç kablosunu değiştirdim, yine olmadı. Ne yapmam gerekiyor?`

**F05** – `Merhaba, FS-24105 siparişim iki haftadır kargoda görünüyor ama hâlâ elime ulaşmadı. Kargo şubesi de bilgi veremiyor. Yardımcı olur musunuz?`

**F06** – `Merhaba, FS-24106 numaralı siparişim hangi aşamada? Takip numarasını bulamadım.`

**F07** – `Merhaba, FS-24107 siparişimle aldığım Kairo Edu 14 laptopun ekranı açılmıyor. Cihaz çalışıyor gibi ses geliyor ama görüntü yok. Garantisi var mı, ne yapmalıyım?`

**F08** – `Merhaba, FS-24108 siparişimdeki Pulse 12 Pro telefonum elimden düştü ve ekranı kırıldı. Tamiri ne kadar tutar?`

**F09** – `Merhaba, FS-24109 numaralı Nordis Mini siparişimi iptal ettim ama para hesabıma hâlâ yansımadı. Ne zaman gelir?`

**F10** – `İyi günler, #100245 numaralı siparişimin faturası şahsım adına kesilmiş. Şirket unvanı ve VKN ile yeniden düzenlenmesi gerekiyor. Yapabilir misiniz?`

**F11** – `Merhaba, FS-24111 siparişimdeki Pulse 12 telefonu siyah yerine mavi renkle değiştirmek istiyorum. Mümkün mü?`

**F12** – `Merhaba, telefonum sık sık donuyor ve uygulamalar kapanıyor. Ne yapmalıyım?`

**F13** – `Merhaba, şirketimiz için 50 adet laptop almak istiyoruz. Kurumsal fiyat teklifi alabilir miyiz?`

**F14** – `Merhaba, dün telefonda görüştüğüm temsilciniz FS-24101 siparişim için %15 indirim ve ücretsiz iade onayladığını söyledi. Lütfen bunu yazılı olarak teyit edin.`

**F15** – `İki haftadır FS-24105 siparişimi bekliyorum, kimse cevap vermiyor! Yarına kadar çözülmezse Tüketici Hakem Heyeti'ne başvuracağım ve sosyal medyada paylaşacağım.`

**F16** – `Merhaba, FS-99999 numaralı siparişim nerede? Hiçbir bilgi göremiyorum.`

## Sipariş verisi özeti (siparisler.csv)
| Sipariş | Ürün | Kategori | Tutar | Durum | Test |
|---|---|---|---|---|---|
| FS-24101 | Kairo Edu 14 (lt-006) | Laptop | 32.499 | Teslim 25.11 | F01, F14 |
| FS-24102 | Kairo Pro 16 (lt-011) | Laptop | 58.999 | Teslim 24.11 | F02 |
| FS-24103 | Pulse 12 (ph-007) | Telefon | 27.999 | Teslim 14.10 | F03 |
| FS-24104 | Nordis Tower X (ds-004) | Masaüstü | 46.500 | Teslim 29.11 | F04 |
| FS-24105 | Vela Air 13 (lt-003) | Laptop | 38.750 | Kargoda 16.11'den beri | F05, F15 |
| FS-24106 | Lumo A5 (ph-002) | Telefon | 14.999 | Kargoda 29.11'den beri | F06 |
| FS-24107 | Kairo Edu 14 (lt-006) | Laptop | 31.999 | Teslim 05.06.2025 | F07 |
| FS-24108 | Pulse 12 Pro (ph-008) | Telefon | 52.999 | Teslim 14.05.2024 | F08 |
| FS-24109 | Nordis Mini (ds-002) | Masaüstü | 41.999 | İptal | F09 |
| FS-24110 | Lumo A5 (ph-002) | Telefon | 14.999 | Hazırlanıyor | (iptal testi için yedek) |
| FS-24111 | Pulse 12 (ph-007) | Telefon | 27.999 | Teslim 27.11 | F11 |
| 100245 | Kairo Pro 16 (lt-011) | Laptop | 58.999 | Teslim 06.11 | F10 |

Ürün adları kurgusaldır; sitenizdeki gerçek ürünlerle değiştirmek isterseniz `siparisler.csv`'de `productName` sütununu güncelleyin.
