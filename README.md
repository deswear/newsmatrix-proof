# Açık Editoryal Metodoloji & Mühendislik Kanıt Vitrini

> **Türkçe özet & İngilizce özet / Salt-okunur şeffaflık deposu (Read-only Transparency Repository)**

Bu depo, [newsmatrix.news](https://newsmatrix.news) çok ülkeli haber karşılaştırma yaklaşımının **editoryal doğrulama ilkelerini**, **kaynak şeffaflığını**, **düzeltme günlüğü şemasını** ve **halka açık mühendislik kanıtlarını** belgeleyen bağımsız ve salt-okunur bir vitrin deposudur.

**English summary:** This read-only repository documents the open editorial methodology, reference news source directory, verification standards, correction-log schema, and publicly verifiable engineering repositories associated with [newsmatrix.news](https://newsmatrix.news).

---

## Ne Amaçlar?

- Aynı gelişmenin farklı ülke ve yayınların dilinde nasıl çerçevelendiğini karşılaştırma yöntemini şeffaf biçimde paylaşmak.
- Özetlenen her iddianın **birincil kaynak adı + tarih + doğrulanabilir referans** ile nasıl eşleştirildiğini göstermek.
- Hata veya eksik bağlam tespit edildiğinde izlenen açık düzeltme prosedürünü yayımlamak.
- Mühendislik kalitesini doğrulanabilir, açık kaynaklı projeler üzerinden göstermek.

## Halka Açık Doğrulanabilir Mühendislik Portföyü

| Proje | Alan | Açık Kaynak Repo |
| :--- | :--- | :--- |
| **EvidenceRAG** | Kanıt temelli araştırma asistanı, hibrit erişim, sıkı alıntılama ve iddia doğrulama | [deswear/EvidenceRAG](https://github.com/deswear/EvidenceRAG) |
| **agent-pr-gate** | Yapay zekâ destekli PR'lar için deterministik, sıfır bağımlılıklı doğrulama kapıları | [deswear/agent-pr-gate](https://github.com/deswear/agent-pr-gate) |
| **tepegoz-workbench** | Kurumsal KYC / AIDD / ESR uyum ve OSINT inceleme platformu (çevrimdışı sandbox) | [deswear/tepegoz-workbench](https://github.com/deswear/tepegoz-workbench) |
| **fatca-crs-kontrol** | Tek dosyalık çevrimdışı FATCA/CRS müşteri ön kontrol aracı (hukuki tavsiye değildir) | [deswear/fatca-crs-kontrol](https://github.com/deswear/fatca-crs-kontrol) |
| **taksi-telsiz** | Sıfır bağımlılıklı akıllı taksi dağıtım ve PTT telsiz mimarisi (canlı simülatörlü) | [deswear/taksi-telsiz](https://github.com/deswear/taksi-telsiz) |
| **orbital-governance-3d** | Etkileşimli 3B Three.js organizasyon ve yönetişim görselleştiricisi (TR/EN, sıkı CSP) | [deswear/orbital-governance-3d](https://github.com/deswear/orbital-governance-3d) |
| **devlet-arsivleri-soykutugu** | Osmanlı & Cumhuriyet arşivleri (1500–1928) 1:1 belge kanıtlı araştırma aracı | [deswear/devlet-arsivleri-soykutugu](https://github.com/deswear/devlet-arsivleri-soykutugu) |
| **threat-hunter** | Windows & Android ADB için salt-okunur tehdit avı ve kalıcılık tarama paketi | [deswear/threat-hunter](https://github.com/deswear/threat-hunter) |

## Kapsam ve Sınırlar

Bu depo **bilinçli olarak** aşağıdakileri **içermez**:

- Üretim ortamı kimlik bilgileri, ortam değişkenleri veya erişim anahtarları.
- Canlı yayın, dağıtım veya operasyonel altyapı kodu.
- Özel iş mantığı, kişisel veri veya dahili işlem kayıtları.

Bu depo otomatik bir sosyal medya botu **değildir**; yalnızca editoryal şeffaflık ve doğrulama yöntemini belgeleyen statik bir referans kaynağıdır.

## İçindekiler

- [METHODOLOGY.md](METHODOLOGY.md) — 4 aşamalı editoryal doğrulama hattı ve yapay zekâ şeffaflık bildirimi
- [SOURCES.md](SOURCES.md) — Uluslararası ve Türkiye referans haber kuruluşları dizini ve eleme ilkeleri
- [PROOF_STANDARD.md](PROOF_STANDARD.md) — Paylaşım ve teknik iddialarda kanıt standardı ve yayın öncesi kontrol listesi
- [CORRECTIONS.md](CORRECTIONS.md) — Açık düzeltme günlüğü şeması (sentetik örnek kayıt ile)
- [examples/sample_comparison_card.json](examples/sample_comparison_card.json) — Çok ülkeli karşılaştırma kartı örnek veri şeması (`synthetic: true`)
- [SECURITY.md](SECURITY.md) — Güvenlik ve sorumlu bildirim politikası
- [LICENSE](LICENSE) — MIT Lisansı (2026)
