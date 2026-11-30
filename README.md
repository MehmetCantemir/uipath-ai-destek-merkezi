# Akıllı Destek Merkezi – UiPath Agentic Automation

> **EN:** An end-to-end agentic customer-support automation built with **UiPath Maestro**. Support requests submitted on a web shop are read by an RPA robot, classified and evaluated against a company policy by three AI agents, answered automatically when safe, and escalated to a human in **Action Center** when not. A guardrail blocks replies that make promises outside the policy. Every agent was measured with evaluation sets.

Bir e-ticaret sitesinden gelen müşteri destek taleplerini **yapay zekâ ve insanın birlikte** çözdüğü, uçtan uca çalışan bir otomasyon. Basit talepleri agent'lar şirket politikasına dayanarak yanıtlıyor; riskli ya da onay gerektiren talepler destek personeline düşüyor.

![Mimari](assets/mimari.png)

## Ne yapıyor?
1. Müşteri, [Frostbyte](https://tekno-vitrin.vercel.app) sitesindeki destek formunu doldurur. Talep, konusu `Destek - …` ile başlayan bir e-posta olarak destek gelen kutusuna düşer.
2. Bir **RPA workflow'u** okunmamış talebi alır, müşteri adresini e-posta gövdesinden çıkarır ve e-postayı okundu olarak işaretler.
3. Talep **Orchestrator Queue**'ya kaydedilir.
4. **Triage Agent** talebi sınıflandırır (Sipariş / Teknik / İade / Diğer), önceliğini belirler ve AI'a mı insana mı gideceğine karar verir.
5. Sipariş numarası varsa bir **RPA workflow'u** siparişi bulur ve gün hesaplarını yapar.
6. **Policy Agent**, politika dokümanını (**Context Grounding**) okuyarak talebin AI ile çözülüp çözülemeyeceğine karar verir ve dayandığı maddeyi gösterir.
7. Çözülebiliyorsa **Response Agent** müşteriye nazik bir yanıt yazar. **Guardrail**, politikada olmayan bir vaat (indirim, kesin tarih, ücretsiz onarım…) içeren yanıtları engeller.
8. Çözülemiyorsa talep **Action Center**'daki özel bir uygulamada personelin önüne gelir. Personel yanıtı yazar ya da talebi kapatır.
9. Yanıt Outlook ile gönderilir, kuyruktaki kayıt sonucu ile birlikte kapatılır.

![Süreç akışı](assets/surec-akisi.png)

## Kullanılan teknolojiler
| Katman | Teknoloji |
|---|---|
| Orkestrasyon | UiPath **Maestro** (BPMN) |
| AI agent'lar | UiPath **Agent Builder** – 3 agent, evaluation set'ler, **guardrail** |
| Bilgi kaynağı | **Context Grounding** (politika PDF'i, semantic search index) |
| RPA | UiPath Studio Web RPA workflow'ları (VB), Integration Service – Outlook 365 |
| İnsan onayı | **Action Center** + Action App |
| Kayıt | Orchestrator **Queue** (Unique Reference), Storage Bucket |
| Web sitesi | Next.js 15, Vercel, Resend, Claude API ([ayrı depo](https://github.com/MehmetCantemir/TeknoVitrin)) |

## Sonuçlar
| Bileşen | Ölçüm | Sonuç |
|---|---|---|
| Triage Agent | 16 testlik eval set – route / category / orderNumber (Exact Match) | **%100 / %100 / %100** |
| Triage Agent | Özet kalitesi (LLM as a Judge) | %97 |
| Policy Agent | canResolve (Exact Match) | **%100** |
| Policy Agent | Dayanak madde + çözüm (özel LLM judge) | %95 |
| Response Agent | Yanıt kalitesi (özel LLM judge) | %96 |
| Guardrail | Meşru süre ifadesi (yanlış alarm) / vaat içeren girdi / vaat içeren çıktı | Geçti / Engellendi / Engellendi |
| Uçtan uca | Test senaryoları (AI yolu, personel yolu, tuzaklar) | Tüm senaryolar beklenen yoldan |

Eval set ölçümleri ilk veri setiyle (kurgusal ev eşyası şirketi) yapıldı; sistem daha sonra Frostbyte'a uyarlandı ve 16 yeni senaryoyla uçtan uca test edildi. Ayrıntılar: [Test planı](docs/test-plani.md).

## Öne çıkan tasarım kararları
- **Kesin kurallar şemada, esnek kararlar agent'ta.** "Diğer kategorisi her zaman insana gider" bir gateway koşulu; agent'a bırakılmadı.
- **Şüphede insana.** Gateway'lerin varsayılan yolu her zaman personel. Bir değer boş ya da beklenmedik gelirse talep müşteriye yanlış yanıt yerine insana gider.
- **Hesabı kod yapar, yorumu agent.** Teslimattan bu yana geçen gün sayısını RPA workflow'u hesaplar; agent sadece politikayı uygular.
- **İki katmanlı koruma.** Prompt vaat yazmayı yasaklar; prompt bir şekilde aşılırsa guardrail yanıtı engeller.
- **Her e-posta bir kez işlenir.** Sadece okunmamış ve "Destek -" ile başlayan e-postalar seçilir, işlenen işaretlenir. Sistemin kendi "Re: Destek -" yanıtları yeni talep başlatamaz.

## Dokümanlar
| Doküman | İçerik |
|---|---|
| [PDD – Süreç Tasarım Dokümanı](docs/PDD.md) | Mevcut ve hedef süreç, iş kuralları, istisnalar, beklenen faydalar |
| [SDD – Çözüm Tasarım Dokümanı](docs/SDD.md) | Bileşenler, Maestro görevleri, değişkenler, agent'lar, workflow'lar, hata yönetimi |
| [Test planı](docs/test-plani.md) | Eval set'ler, guardrail testleri, uçtan uca senaryolar |
| [Öğrenilenler](docs/ogrenilenler.md) | Geliştirme sırasında karşılaşılan sorunlar ve çözümleri |
| [Prompt'lar](prompts/) | Üç agent'ın ve guardrail'in güncel talimatları |
| [Veri](data/) | Politika PDF'i ve sipariş verisi (kurgusal) |

## Ekran görüntüleri
| | |
|---|---|
| ![Maestro](assets/screenshots/01-maestro-bpmn.png) | ![Debug](assets/screenshots/02-maestro-debug.png) |
| Maestro BPMN süreci | Başarılı bir çalıştırma (Execution Trail) |
| ![Eval](assets/screenshots/03-triage-eval.png) | ![Action Center](assets/screenshots/04-action-center.png) |
| Triage evaluation set sonuçları | Personelin gördüğü Action App ekranı |
| ![Form](assets/screenshots/05-site-form.png) | ![Yanıt](assets/screenshots/06-yanit-eposta.png) |
| Sitedeki destek formu | Müşteriye giden AI yanıtı |

## Not
Şirket politikaları, sipariş verileri ve müşteri adları **kurgusaldır**; destek otomasyonunu göstermek için oluşturulmuştur. Sipariş ve hesap süreçleri simülasyondur.

Proje, UiPath Agentic Automation eğitiminin bitirme projesi olarak geliştirildi.

**[Mehmet CANTEMİR]** · Bilgisayar Mühendisi · [LinkedIn]([https://www.linkedin.com/in/mehmet-cantemir-64000a190/]) · [GitHub](https://github.com/MehmetCantemir)
