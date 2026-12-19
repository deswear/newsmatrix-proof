# Sosyal Medya ve Teknik İddia Kanıt Standardı

Bu belge, kısa biçimli sosyal medya paylaşımlarında ve teknik duyurularda **erişimi zedelemeden** yüksek güvenilirlik ve denetlenebilirlik sağlama standardını tanımlar.

## 1. İki Katmanlı Kanıt Modeli

Her gönderide dış bağlantı yığını kullanmak hem okunabilirliği düşürür hem de platform dağıtımını olumsuz etkileyebilir. Bunun yerine iki katmanlı bir model uygulanır:

| Katman | Nerede Bulunur? | Ne İçerir? | Amaç |
| :--- | :--- | :--- | :--- |
| **Katman 1 — Gönderi İçi Kanıt** | Günlük paylaşımlar ve görsel kartlar | Birincil kaynak adı + yayın tarihi (UTC) + net veri/özet kartı + varsa karşıt perspektif notu | Harici link yığını olmadan anında okunabilir ve denetlenebilir bağlam |
| **Katman 2 — Kalıcı Kanıt Vitrini** | Profil biyografisi, sabitlenmiş (pinned) gönderi veya haftalık özet başlığı | Bu metodoloji deposu bağlantısı + doğrulanabilir halka açık mühendislik depoları | Profili inceleyen okur için derinlik, şeffaflık ve teknik doğrulama |

## 2. Yayın Öncesi Kontrol Listesi

Herhangi bir olgusal veya sayısal iddia yayımlanmadan önce aşağıdaki 6 madde kontrol edilir:

- [ ] **Birincil kaynak belli mi?** İddia, anonim bir aktarıma değil doğrudan kuruluşa, resmî açıklamaya veya birincil veriye dayanıyor mu?
- [ ] **Tarih ve zaman dilimi net mi?** Eski bir haber güncel gibi sunulmuyor mu? (UTC veya açık tarih etiketi eklendi mi?)
- [ ] **Sayı ve alıntılar birebir doğru mu?** Yüzdeler, para birimleri, unvanlar ve doğrudan alıntılar orijinal metinle örtüşüyor mu?
- [ ] **Çoklu perspektif korundu mu?** Çelişkili veya tartışmalı bir konuda en az iki farklı kaynak açısı not edildi mi?
- [ ] **Sentetik/örnek veri açıkça etiketlendi mi?** Örnek veya simülasyon verisi gerçek olay gibi sunulmuyor mu?
- [ ] **Kişisel veri ve gizlilik temiz mi?** Özel iletişim bilgileri, kimlik verisi veya gizli sistem ayrıntıları içermediği doğrulandı mı?

## 3. Hata Bildirimi ve Düzeltme Taahhüdü

Bir paylaşımda doğrulanabilir hata tespit edilirse:
1. İlgili iddia en kısa sürede güncellenir veya düzeltme notu düşülür.
2. Maddi düzeltmeler [CORRECTIONS.md](CORRECTIONS.md) tablosuna birincil kaynak referansıyla eklenir.
3. Özgün hata gizlenmez; okurun önceki ve güncel ifadeyi kıyaslayabilmesi korunur.
