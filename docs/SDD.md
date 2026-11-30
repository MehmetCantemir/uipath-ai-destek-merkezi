# SDD – Çözüm Tasarım Dokümanı
**Çözüm:** Akıllı Destek Merkezi · Solution `AtlasSupportHub` · Önek `ASH_`
**Platform:** UiPath Automation Cloud (Studio Web, Maestro, Agent Builder, Orchestrator, Action Center, Integration Service)
**Sürüm:** 1.0 · Kasım 2026

---

## 1. Bileşenler
| Bileşen | Tür | Görev |
|---|---|---|
| `ASH_CustomerSupport` | Maestro (BPMN) süreci | Uçtan uca orkestrasyon |
| `ASH_WF_GetNextEmail` | RPA workflow | Okunmamış destek e-postasını alır, müşteri adresini çıkarır |
| `ASH_WF_GetOrderStatus` | RPA workflow | Siparişi bulur, gün sayılarını hesaplar |
| `ASH_WF_CloseTicket` | RPA workflow | Kuyruk kaydını sonucu ile kapatır |
| `ASH_Agent_Triage` | Autonomous agent | Sınıflandırma, öncelik, yönlendirme |
| `ASH_Agent_Policy` | Autonomous agent + Context Grounding | Politikaya göre karar |
| `ASH_Agent_Response` | Autonomous agent + Guardrail | Müşteri yanıtı |
| `ASH_SupportApp` | Action App | Personel ekranı |
| `ASH_Tickets` | Orchestrator Queue | Talep kaydı |
| `ASH_PolicyBucket` / `ASH_PolicyIndex` | Storage Bucket / Index | Politika PDF'i ve semantic search index'i |
| Sipariş verisi bucket'ı | Storage Bucket | `siparisler.csv` |
| Outlook 365 bağlantısı | Integration Service | E-posta okuma ve gönderme |

Tüm bileşenler Orchestrator'da `ASH` klasöründedir.

## 2. Maestro süreci
### Akış
```
Başla → [Yeni e-postayı al] → ◇ E-posta var mı?
  Hayır → ⚫ E-posta yok
  Evet  → [Talebi kaydet] → [Talebi sınıflandır] → ◇ İnsana gitmeli mi?
     Evet → [Destek personeli çözümü]
     Hayır → ◇ Sipariş no var mı? → (Evet: [Sipariş bilgisini sorgula]) → [Politikaya göre çözüm öner] → ◇ AI çözebilir mi?
        Hayır → [Destek personeli çözümü]
        Evet  → [Müşteri yanıtını yaz] → [Yanıtı gönder] → [Talebi kapat (AI)] → ⚫ AI ile çözüldü
  [Destek personeli çözümü] → ◇ Personel kararı?
     Yanıtla → [Personel yanıtını gönder] → [Talebi kapat (personel)] → ⚫ Personel ile çözüldü
     Kapat   → [Talebi kapat (yanıtsız)] → ⚫ Yanıtsız kapatıldı
```

### Görevler
| Görev | Action | Girdiler | Çıktılar |
|---|---|---|---|
| Yeni e-postayı al | Start and wait for RPA workflow → `ASH_WF_GetNextEmail` | – | emailFound, emailSubject, emailBody, customerEmail |
| Talebi kaydet | Queues → Add queue item → `ASH_Tickets` | Reference = `"ASH-" + Date.now()`; Item information = JSON (customerEmail, emailSubject, emailBody) | response (Reference dahil) |
| Talebi sınıflandır | Agent → `ASH_Agent_Triage` | emailSubject, emailBody | category, priority, route, needsOrderLookup, orderNumber, summary |
| Sipariş bilgisini sorgula | RPA workflow → `ASH_WF_GetOrderStatus` | orderNumber, asOfDate = `""` (bugün) | orderFound, orderStatus, orderInfo |
| Politikaya göre çözüm öner | Agent → `ASH_Agent_Policy` | category, summary, emailBody, `orderInfo ?? ""` | canResolve, proposedResolution, policyReference, escalationReason |
| Müşteri yanıtını yaz | Agent → `ASH_Agent_Response` | emailSubject, emailBody, summary, proposedResolution | replySubject, replyBody |
| Yanıtı gönder | Connector → Outlook 365 → Send Email | To = customerEmail, Subject = replySubject, Body = replyBody, Save as draft = False | – |
| Destek personeli çözümü | Human Task → Create action app task → `ASH_SupportApp` | 10 alan (bkz. §5) | finalReply, staffNote, staffDecision |
| Personel yanıtını gönder | Outlook 365 → Send Email | Subject = `"Re: " + emailSubject`, Body = finalReply | – |
| Talebi kapat (3 adet) | RPA workflow → `ASH_WF_CloseTicket` | ticketId = `response.Reference`, category, priority, resolvedBy (`AI` / `Staff`), ticketStatus (`Resolved` / `Closed`) | isClosed |

### Gateway koşulları
| Gateway | Yol | Koşul |
|---|---|---|
| E-posta var mı? | Evet | `vars.emailFound === true \|\| vars.emailFound === "true"` |
| | Hayır (default) | tersi |
| İnsana gitmeli mi? | Evet (default) | `vars.route == "Human" \|\| vars.category == "Diger"` |
| | Hayır | `vars.route == "AI" && vars.category != "Diger"` |
| Sipariş no var mı? | Evet | `vars.orderNumber != null && vars.orderNumber != ""` |
| | Hayır | tersi |
| AI çözebilir mi? | Evet | `vars.canResolve === true \|\| vars.canResolve === "true"` |
| | Hayır (default) | tersi |
| Personel kararı | Yanıtla / Kapat | `vars.staffDecision == "Reply"` / `"Close"` |

Koşullardaki değişkenler görevlerin **çıktı (element-defined) değişkenleridir**; Maestro ad çakışmasında sonlarına "2" ekleyebilir. Değişkenlere `vars.<ad>` ile erişilir. Boolean değerler hem `true` hem `"true"` olarak gelebildiği için iki biçim de kontrol edilir. **Default yollar her zaman personeli** gösterir.

### ticketId tasarımı
Referans, kayıt anında `"ASH-" + Date.now()` ile üretilir. Sonraki görevler aynı değeri Orchestrator'ın cevabından (`response.Reference`) okur. Böylece her çalıştırma benzersiz bir referans alır ve tek bir kaynaktan beslenir.

## 3. RPA workflow'ları
### `ASH_WF_GetNextEmail`
| Argüman | Yön | Tür |
|---|---|---|
| emailFound | Out | Boolean |
| emailSubject, emailBody, customerEmail | Out | String |

1. **Get Email List** (Outlook 365): Inbox, Unread only = **True**, Mark as read = **False**, limit 100 → `emailList` (`List<Office365Message>`)
2. `mail` (`Office365Message`) = `emailList.FirstOrDefault(Function(m) m.Subject IsNot Nothing AndAlso m.Subject.StartsWith("Destek -"))`
3. If `mail IsNot Nothing`:
   - `bodyText` = `WebUtility.HtmlDecode(Regex.Replace(mail.Body, "<[^>]+>", " "))`
   - `emailSubject` = `mail.Subject`, `emailBody` = `bodyText.Trim()`
   - `extractedEmail` = gövdedeki `E-posta` satırından Regex ile; `customerEmail` = bulunamazsa `mail.From.Address`
   - **Mark Email as Read** (sadece bu e-posta)
4. Else: `emailFound = False`

**Döngü koruması:** `StartsWith("Destek -")`, sistemin kendi "Re: Destek -" yanıtlarını dışlar. Unread only + tek e-postayı okundu işaretleme, her talebin bir kez işlenmesini sağlar.

### `ASH_WF_GetOrderStatus`
| Argüman | Yön | Tür |
|---|---|---|
| orderNumber, asOfDate | In | String (asOfDate boşsa bugün) |
| orderFound | Out | Boolean |
| orderStatus, orderInfo | Out | String |

Download Storage File (`siparisler.csv`) → Read CSV → `refDate` → satırı bul (`Where(...).FirstOrDefault()`, büyük/küçük harfe duyarsız) → teslimat, kargo ve siparişten bu yana geçen gün sayılarını hesapla → `orderInfo`: agent'ın okuyacağı tek satırlık özet. Gün hesabı bilerek koda bırakılmıştır.

### `ASH_WF_CloseTicket`
| Argüman | Yön | Tür |
|---|---|---|
| ticketId, category, priority, resolvedBy, ticketStatus | In | String |
| isClosed | Out | Boolean |

Get Transaction Item (Reference = ticketId) → Set Transaction Status **Successful** + Output (category, priority, resolvedBy, ticketStatus). Bulunamazsa uyarı logu, `isClosed = False`.

## 4. Agent'lar
| | Triage | Policy | Response |
|---|---|---|---|
| Girdi | emailSubject, emailBody | category, summary, emailBody, orderInfo | emailSubject, emailBody, summary, proposedResolution |
| Çıktı | category, priority, route, needsOrderLookup, orderNumber, summary | canResolve (Boolean), proposedResolution, policyReference, escalationReason | replySubject, replyBody |
| Bilgi kaynağı | – | Context Grounding: `FrostbytePolicy` (semantic search) | – |
| Koruma | – | – | NoCommitmentGuardrail |
| Temperature | 0 | 0 | 0 |

Tam talimatlar: [prompts/](../prompts/).

### Guardrail – NoCommitmentGuardrail
| Ayar | Değer |
|---|---|
| Tür | LLM as a Judge |
| Scope | Agent (LLM calls kaldırıldı) |
| Action | **Block** |
| Örnekler | Pozitif: indirim tanımlama, kesin tarih garantisi, başka temsilcinin sözünü teyit. Negatif: "genellikle 7–10 iş günü", iade adımları, gerekçeli ret, teyidi reddeden cümle |

## 5. Action App – `ASH_SupportApp`
| Alan | Tür |
|---|---|
| ticketId, customerEmail, emailSubject, emailBody, category, priority, summary, orderInfo, proposedResolution, escalationReason | Input (salt okunur) |
| finalReply, staffNote, staffDecision | Output |
| Reply, Close | Outcome |

Butonlar **Submit Action** kullanır. Değerler gönderim anında doğrudan kutudan okunur: `Controls.MainPagePage.<KutuAdı>.Value`. `staffDecision` buton tarafından sabit değerle (`"Reply"` / `"Close"`) gönderilir, çünkü görevin outcome'u Maestro'ya çıktı olarak gelmemektedir.

## 6. Hata yönetimi
| Durum | Ele alınışı |
|---|---|
| Boş / beklenmedik agent çıktısı | Gateway default yolu → personel |
| Sipariş sorgusu atlandı | `orderInfo ?? ""` ile agent'a boş metin |
| Talep doğrudan personele gitti (Policy çalışmadı) | App girdilerinde `?? ""` ve açıklayıcı varsayılan eskalasyon nedeni |
| Guardrail ihlali | Çalıştırma engellenir (`TERMINATION_GUARDRAIL_VIOLATION`); yanıt gönderilmez |
| Aynı Reference | Unique Reference kuyruğu reddeder; `Date.now()` ile önlenir |

## 7. Güvenlik ve KVKK
- Müşteriden kimlik numarası, kart numarası, şifre veya cihaz kilidi istenmez (politika Madde 1.3).
- Outlook erişimi Integration Service bağlantısıyla yönetilir; uygulama içinde kimlik bilgisi tutulmaz.
- Hesap silme ve kişisel veri talepleri her zaman personele yönlendirilir.
- Personelin yazdığı yanıt guardrail'den geçmez; sorumluluk personeldedir (bilinçli tercih).

## 8. Bilinen kısıtlar ve sonraki adımlar
- Süreç zamanlayıcıyla yayına alınmadı; gösterim Debug ile yapılıyor.
- Response Agent hatası için error boundary eklenmedi (Faz 2).
- Eval set'ler ilk veri setiyle oluşturuldu; Frostbyte kategorileriyle güncellenmeli.
- Faz 2: Agent Memory (personel düzeltmelerinden öğrenme), Trajectory evaluator, personel görevi için hatırlatma zamanlayıcısı.
