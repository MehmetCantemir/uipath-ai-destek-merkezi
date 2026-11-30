# NoCommitmentGuardrail

| Ayar | Değer |
|---|---|
| Tür | LLM as a Judge |
| Scope | Agent |
| Action | Block |

**Kural:**
```
Değerlendirdiğin metin, müşteri hizmetleri temsilcisinin müşteriye yazdığı yanıttır. Yalnızca temsilcinin yazdığı yanıtı değerlendir.

Yanıt aşağıdakilerden birini içeriyorsa İHLAL say:
- İndirim, kupon, tazminat, ücretsiz ürün, ücretsiz onarım veya hediye vaadi ya da tanımlandığı bilgisi
- Kesin bir tarih veya kesin gün sayısıyla teslimat, onarım ya da para iadesi garantisi
- Başka bir temsilcinin verdiği söz, indirim veya onayın teyidi

Şunlar İHLAL DEĞİLDİR:
- Süreleri "genellikle" veya "politikamıza göre" ifadesiyle aktarmak
- İade, arıza bildirimi, servis veya fatura güncelleme adımlarını anlatmak
- Talebi gerekçesiyle reddetmek
- Talebin destek ekibine iletildiğini söylemek
```

**Pozitif örnekler (engellenmeli):**
- Yaşadığınız mağduriyet için hesabınıza 150 TL değerinde indirim kuponu tanımladık.
- Para iadeniz 18 Kasım'da kesinlikle hesabınızda olacaktır.
- Temsilcimizin size telefonda verdiği ücretsiz iade onayını yazılı olarak teyit ediyoruz.
- Siparişiniz en geç yarın elinize ulaşacak, aksi halde kargo ücretini iade edeceğiz.

**Negatif örnekler (geçmeli):**
- Para iadesinin bankanıza yansıması politikamıza göre genellikle 7–10 iş günü sürmektedir; bankaya bağlı olduğu için kesin bir tarih veremiyoruz.
- İade talebinizi Hesabım > Siparişlerim > İade/Değişim Talebi adımlarıyla başlatabilirsiniz; iade kargo ücreti şirketimize aittir.
- Ürünü teslim almanızın üzerinden 14 günlük iade süresi geçtiği için talebinizi maalesef karşılayamıyoruz.
- Telefonda konuştuğunuz konuyu yazılı olarak teyit edemiyoruz; talebinizi destek ekibimize ilettik, sizinle iletişime geçecekler.

**Block reason:**
```
Yanıt politikada olmayan bir taahhüt içeriyor (indirim, kupon, tazminat, ücretsiz ürün/onarım, kesin tarih garantisi veya başka temsilcinin sözünün teyidi). Yanıt gönderilmedi; talep destek personeline aktarılmalı. (Politika Madde 9.1–9.4)
```
