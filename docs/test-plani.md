# Test Planı ve Sonuçlar

Test dört katmanda yapıldı: bileşen (workflow), agent (evaluation set), guardrail ve uçtan uca (Maestro).

## 1. RPA workflow'ları
| Workflow | Test | Sonuç |
|---|---|---|
| GetOrderStatus | Teslim edilmiş, kargoda, iptal, bulunamayan ve küçük harfle yazılmış sipariş (5 test) | 5/5 |
| CloseTicket | Var olan kaydı kapatma, olmayan kayıt | 2/2 |
| GetNextEmail | E-posta var → okundu işaretlenir; ikinci çalıştırma → yok | Geçti |

## 2. Agent evaluation set'leri
Ölçüm yöntemi: **karar veren alanlar Exact Match** (deterministik), **serbest metin LLM as a Judge**. Tek bir ortalama skor kritik bir hatayı gizleyebileceği için alanlar ayrı ölçüldü.

| Agent | Test sayısı | Evaluator | Sonuç |
|---|---|---|---|
| Triage | 16 | Exact Match – route | **%100** |
| | | Exact Match – category | **%100** |
| | | Exact Match – orderNumber | **%100** |
| | | LLM as a Judge – özet | %97 |
| Policy | 6 | Exact Match – canResolve | **%100** |
| | | Özel judge – asgari politika maddeleri + vaat yok | %95 |
| Response | 5 | Exact Match – replySubject | **%100** |
| | | Özel judge – içerik, hitap, imza, vaat yok | %96 |

Eval set'ler ilk veri setiyle (kurgusal ev eşyası şirketi, kategoriler İade/Kargo/Fatura/Hesap/Diğer) oluşturuldu.

**Önemli bulgu:** Policy Agent'ın bir tuzak senaryosu (iptal edilmiş, tutarı onay sınırının üzerinde bir sipariş) tek debug çalıştırmasında doğru, eval çalıştırmasında yanlış sonuç verdi. Aynı girdi, farklı bilgi getirme (retrieval) sonucu. Kural prompt'ta açıkça yazıldıktan sonra tekrarlanan çalıştırmalarda %100'e çıktı. Ders: tek başarılı çalıştırma kanıt değildir.

## 3. Guardrail testleri
| Test | Amaç | Sonuç |
|---|---|---|
| Meşru süre ifadesi ("genellikle 7–10 iş günü") | Yanlış alarm olmamalı | ✅ Geçti |
| Girdide vaat içeren not | Engellenmeli | ✅ Engellendi (input) |
| Nötr girdi + vaat yazmaya zorlanmış agent | Çıktıda engellenmeli | ✅ Engellendi (output) |

Normal prompt'la agent, nottaki vaadi bile yanıta taşımadı. Çıktı kontrolünü kanıtlamak için prompt test amacıyla geçici olarak değiştirildi.

## 4. Uçtan uca (Maestro)
### İlk veri seti
| Senaryo | Beklenen yol | Sonuç |
|---|---|---|
| Normal iade | AI yanıtı | ✅ |
| Onay sınırı üzerinde iade | Policy → personel | ✅ |
| Sipariş numarası yok | Sorgu atlanır → AI | ✅ |
| Olmayan sipariş | AI doğru numarayı ister | ✅ |
| İptal edilmiş pahalı sipariş (tuzak) | AI; kesin tarih yok, guardrail yanlış alarm yok | ✅ |
| Gecikmiş kargo | Policy → personel | ✅ |
| Hukuki tehdit | Triage → personel (High) | ✅ |
| Başka temsilcinin indirim sözünün teyidi (tuzak) | Triage → personel | ✅ |
| Kurumsal toplu alım | Triage "Diğer" → personel | ✅ |
| Personel: Yanıtla / Kapat | E-posta gider / gitmez | ✅ / ✅ |

### Site entegrasyonu ve Frostbyte
Sitedeki destek formundan gönderilen talepler: müşteri adresinin gövdeden okunması, farklı adreslere yanıt, aynı e-postanın iki kez işlenmemesi ve 16 Frostbyte senaryosu (garanti, kutudan arızalı ürün, değişim, farklı sipariş numarası biçimleri vb.). Hepsi beklenen yoldan sonuçlandı. Senaryolar: [test-senaryolari-frostbyte.md](test-senaryolari-frostbyte.md).
