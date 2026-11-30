# PDD – Süreç Tasarım Dokümanı
**Süreç:** Müşteri destek taleplerinin karşılanması
**Kurgusal şirket:** Frostbyte Teknoloji A.Ş. (laptop, masaüstü bilgisayar, telefon satan çevrimiçi mağaza)
**Çözüm adı:** Akıllı Destek Merkezi (`ASH_` öneki)
**Sürüm:** 1.0 · Kasım 2026

---

## 1. Amaç
Destek ekibine gelen taleplerin önemli bir kısmı politikada cevabı açıkça yazılı, tekrar eden sorulardır: iade adımları, kargo durumu, garanti süresi, şifre sıfırlama. Bu süreç, bu talepleri yapay zekâ ile otomatik yanıtlamayı, riskli ve onay gerektiren talepleri ise ayıklayıp gerekli bilgiyle birlikte personele iletmeyi amaçlar.

## 2. Kapsam
**Kapsam içinde**
- Web sitesindeki destek formundan gelen ve e-posta olarak iletilen talepler
- Konular: sipariş/kargo/fatura, teknik destek/garanti, iade/değişim, diğer
- Sipariş bilgisi sorgulama (sipariş numarası verilmişse)
- Otomatik yanıt ve personel onaylı yanıt

**Kapsam dışında**
- Telefon ve canlı sohbet kanalları
- Para iadesinin ödeme sistemi üzerinden fiilen yapılması
- Garanti dışı onarım fiyatlandırması (teknik servis yapar)

## 3. Mevcut süreç (As-Is)
| # | Adım | Yapan | Sorun |
|---|---|---|---|
| 1 | Destek gelen kutusunu düzenli kontrol et | Personel | Talepler bekler; yoğun saatlerde gecikme |
| 2 | Talebi oku, konusunu belirle | Personel | Her talep elle okunur |
| 3 | Sipariş numarası varsa sipariş sisteminde ara | Personel | Sistemler arası kopyala-yapıştır |
| 4 | Politika dokümanında ilgili kuralı bul | Personel | Kurallar farklı yorumlanabilir; tutarsız yanıtlar |
| 5 | Yanıtı yaz ve gönder | Personel | Süreler veya haklar konusunda yanlış söz verme riski |
| 6 | Talebi kayıt sistemine işle | Personel | Çoğu zaman atlanır; raporlama zor |

## 4. Hedef süreç (To-Be)
| # | Adım | Yapan | Not |
|---|---|---|---|
| 1 | Okunmamış destek e-postasını al, müşteri adresini çıkar | **Robot** (RPA) | Her e-posta bir kez işlenir |
| 2 | Talebi kuyruğa kaydet | **Robot** | Her talebin benzersiz bir referansı olur |
| 3 | Talebi sınıflandır, öncelik ve yönlendirme belirle | **AI** (Triage Agent) | Riskli talepler doğrudan personele |
| 4 | Sipariş numarası varsa siparişi bul, gün sayılarını hesapla | **Robot** (RPA) | Hesap kodla yapılır, AI'a bırakılmaz |
| 5 | Politikaya göre değerlendir: AI çözebilir mi? | **AI** (Policy Agent) | Dayanak madde numarasıyla |
| 6a | Çözülebiliyorsa yanıtı yaz, vaat kontrolünden geçir, gönder | **AI** (Response Agent + Guardrail) | Politikada olmayan söz engellenir |
| 6b | Çözülemiyorsa personele görev aç | **Robot** → **Personel** (Action Center) | Personel AI'ın değerlendirmesini görür |
| 7 | Personel yanıtı yazar ya da yanıtsız kapatır | **Personel** | |
| 8 | Talebi sonucu ile birlikte kapat | **Robot** | Kim çözdü (AI/personel), durum |

## 5. Aktörler
| Aktör | Rol |
|---|---|
| Müşteri | Destek formunu doldurur, yanıtı e-postayla alır |
| Destek personeli | Action Center'da kendisine düşen talepleri yanıtlar veya kapatır |
| Robot (RPA) | E-posta okuma, sipariş sorgulama, kuyruk kaydı |
| AI agent'lar | Sınıflandırma, politika değerlendirmesi, yanıt yazma |

## 6. İş kuralları
### Yönlendirme (Triage)
| Kural | Sonuç |
|---|---|
| Hukuki süreç ifadesi (Tüketici Hakem Heyeti, avukat, dava) veya sosyal medya tehdidi | Öncelik **High**, **personele** |
| Başka bir temsilcinin verdiği söz/indirim/onayın teyidi isteniyor | **Personele** |
| Hesap silme, KVKK, hesap e-posta değişikliği | **Personele** |
| Kategori "Diğer" (kurumsal satış, toplu alım vb.) | **Personele** (şemada sabit kural) |
| Diğer tüm talepler | AI değerlendirmesine |

### Politika (Policy) – personele aktarılanlar
| Durum | Madde |
|---|---|
| 40.000 TL üzeri iade (cayma hakkı) | 2.4 |
| Değişim talepleri (stok/fiyat farkı) | 2.5 |
| 20 iş gününü aşan servis kaydı | 4.4 |
| Ücretli onarım fiyat talebi | 4.6 |
| Kargoya verilişten sonra 7 günü aşan teslimat | 6.3 |
| Siparişten sonra 7 günü aşan fatura düzeltmesi | 7.3 |

**Bilinçli istisnalar:** İptal edilen siparişin para iadesi ve kutudan arızalı çıkan ürün, tutar 40.000 TL'yi aşsa bile "iade onayı" kuralına takılmaz.

### Yanıt kuralları
- Politikada olmayan indirim, kupon, tazminat, ücretsiz onarım veya **kesin tarih** verilmez.
- Süreler "politikamıza göre genellikle" ifadesiyle aktarılır.
- Garanti kapsamı uzaktan kesinleştirilmez ("teknik servis incelemesinden sonra belirlenir").

## 7. İstisnalar ve hata durumları
| Durum | Davranış |
|---|---|
| Gelen kutusunda işlenecek e-posta yok | Süreç "E-posta yok" ile biter |
| Sipariş numarası verilmemiş | Sipariş sorgusu atlanır, politika değerlendirmesi yapılır |
| Sipariş bulunamadı | AI müşteriden doğru numarayı ister |
| Agent beklenmedik/boş değer döndürdü | Gateway varsayılan yolu → **personel** |
| Yanıtta politikada olmayan vaat | Guardrail yanıtı engeller, gönderilmez |
| Personel yanıt yazmadan kapattı | Müşteriye e-posta gitmez, kayıt "Closed" |

## 8. Beklenen faydalar
| Ölçüt | Mevcut | Hedef |
|---|---|---|
| İlk yanıt süresi (otomatik çözülen talepler) | Personelin kutuyu kontrol sıklığına bağlı | Dakikalar |
| Yanıt tutarlılığı | Personelden personele değişir | Her yanıt aynı politika maddesine dayanır |
| Yanlış söz verme riski | Var | Prompt + guardrail ile engelleniyor |
| Personelin talep başına harcadığı süre | Okuma + arama + yazma | Sadece onay gerektiren taleplerde; AI özeti ve önerisi hazır gelir |
| Kayıt ve raporlama | Elle, eksik | Her talep kuyrukta; sonuç (AI/personel/kapatıldı) ile |

Rakamsal kazanımlar (ör. otomatik çözülme oranı) gerçek talep hacmiyle ölçülmelidir; bu proje kurgusal veriyle geliştirilmiştir.

## 9. Varsayımlar ve kısıtlar
- Talepler e-posta kanalıyla gelir; konu satırı `Destek -` ile başlar.
- Müşteri adresi e-posta gövdesindeki "E-posta" satırından (yoksa gönderenden) alınır.
- Sipariş verisi bir CSV dosyasından okunur (gerçek sistemde API/veritabanı).
- Ortam: UiPath Community Plan; Data Fabric kullanılmadı.
