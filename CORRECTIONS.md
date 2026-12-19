# Açık Düzeltme Günlüğü (Corrections Log)

Bu dosya, maddi hata, yanlış tarih/sayı, çeviri sapması veya eksik bağlam tespit edildiğinde kullanılan **şeffaf düzeltme kaydı** şemasını tanımlar.

## Şema

| Date UTC | Topic | Original Claim | Correction | Primary Source |
| :--- | :--- | :--- | :--- | :--- |
| `2026-01-01T00:00Z` | `[SYNTHETIC EXAMPLE]` Örnek Enerji Raporu Başlığı | Sentetik örnekte yıllık artış oranı "%12" olarak yazıldı. | Sentetik örnek düzeltmesi: Gerçek rapor özetindeki dönem bazlı oran "%10,8" (2025 tam yıl değil, ilk 3 çeyrek verisi). | `[SYNTHETIC EXAMPLE]` Resmî İstatistik Kurumu Bülteni (Örnek Referans) |

> **Not:** Yukarıdaki satır yalnızca tablo formatını göstermek amacıyla eklenmiş **tamamen sentetik** bir örnektir (`[SYNTHETIC EXAMPLE]`); gerçek bir haber veya düzeltme kaydını temsil etmez.

## Kayıt Kuralları

1. Tarihler ISO-8601 UTC formatında (`YYYY-MM-DDTHH:MMZ`) yazılır.
2. Özgün ifade silinmez; "Original Claim" sütununda özetlenerek "Correction" ile birlikte korunur.
3. Her düzeltme mutlaka doğrulanabilir bir **Primary Source** referansı ile kapatılır.
4. Yazım/imla düzeltmeleri dışındaki tüm anlam, sayı, tarih ve atıf değişiklikleri bu günlüğe işlenir.
