# Öğrenilenler

Geliştirme sırasında karşılaşılan sorunlar, nedenleri ve çözümleri.

## Maestro
| Sorun | Neden | Çözüm |
|---|---|---|
| Gateway'ler hata vermeden yanlış yola gidiyordu | Koşullar `route == "Human"` biçiminde yazılmıştı; Maestro değişkenlere `vars.` önekiyle erişiyor. Önceksiz yazım kaydediliyor ama çalışma anında değer bulunamıyor | `vars.route`. Doğrulama: koşul editöründe değişken için test kutusu çıkıyorsa yazım doğru |
| Değişkenler boş geliyordu | Görev çıktıları göreve ait (element-defined) değişkenlere yazılıyor; elle oluşturulan aynı adlı süreç değişkenleri boş kalıyor ve Maestro çıktılara "2" ekliyor | Koşullarda ve girdilerde görev çıktısı olan değişkeni seçmek |
| "No condition for an outgoing flow was met" | Ekisiz (boş) değişken, `!vars.x == true` öncelik hatası, kapalı default path | `!(...)` parantezi, default path'i insana açmak |
| Boolean karşılaştırması tutmuyordu | Değer bazen `"true"` metni olarak geliyor | `=== true \|\| === "true"` |
| "Failed to create queue-item" | Unique Reference kuyruğa aynı referans | `"ASH-" + Date.now()` |
| Outlook tetikleyicisi süreci başlatıyor ama içerik boş | Tetikleyici çıktısı null | Okunmamış e-postaları okuyan RPA workflow'u (dispatcher deseni) |

## Agent'lar
| Sorun | Neden | Çözüm |
|---|---|---|
| Exact Match %0 | Evaluator tüm çıktıyı karşılaştırıyordu; serbest metin (özet) hiç eşleşmez | Target output field'ı tek bir alana daraltmak |
| Tek LLM skoru (%94) yanıltıcıydı | Ortalama, kritik alandaki hatayı gizler | Karar alanları için ayrı Exact Match evaluator'ları |
| Aynı girdiye farklı karar | Context Grounding her çalıştırmada farklı parçalar getirebiliyor | Kritik kuralı prompt'a açıkça yazmak, eval'i birkaç kez çalıştırmak |
| Çıktı adı `summer` | Yazım hatası | LLM judge'ın gerekçe metni yakaladı |
| Guardrail ayarları Log modunda kalmış | Arayüzde kaydedilmemiş | Ayarları trace'ten (guardrailConfiguration) doğrulamak |

## Action App
| Sorun | Neden | Çözüm |
|---|---|---|
| Personelin yazdığı yanıt Maestro'ya gitmiyordu | Kutunun değeri gönderilmiyordu | Submit Action override'ında kutuyu doğrudan okumak: `Controls.<Sayfa>Page.<Kutu>.Value` (Respond to Request şablonu incelenerek bulundu) |
| Personelin bastığı buton Maestro'ya gelmiyordu | Outcome görev çıktısı olarak sunulmuyor | Ek output `staffDecision`, butonlar sabit değer gönderiyor |

## Genel dersler
- **Hata yoksa ama sonuç yanlışsa** ilk bakılacak yer değişken adlarıdır.
- **Kaydedilmesi doğru olduğu anlamına gelmez.** İfade editöründeki kırmızı çizgiler ve test kutuları ipucu verir.
- **Bilmediğin arayüzde tahmin etme, çalışan örneğe bak.** Şablonu incelemek üç başarısız denemeden hızlıydı.
- **Kesin kural şemada, esnek karar agent'ta.** Hesabı kod, yorumu AI yapar.
