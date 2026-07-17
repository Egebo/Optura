<div align="center">
  <img src="images/logo.png" alt="Optura logo" width="160">

  # Optura — Akıllı Mutfak Asistanı

  Market fişini fotoğrafla; uygulama ürünleri tanısın, ev erzağını takip etsin, son kullanma tarihlerini tahmin edip bozulmadan önce haber versin.

  **Şu an TestFlight'ta** · iOS
</div>

---

> **Not:** Optura, kuzenimle birlikte kurduğumuz bir girişim projesidir. Lansman öncesinde kaynak kodu kapalıdır; bu repo projeyi ve mimari kararları tanıtmak içindir.

## Nasıl Çalışır

```
🧾 Fiş Tara  →  🔍 OCR + AI  →  📦 Erzak Listesi  →  🔔 Akıllı Bildirim
```

1. **Fiş Tara** — marketten aldıklarının fişini kameraya göster
2. **OCR + AI** — ML Kit OCR + GPT-4o fişi okur, ürünleri tanır ve kategorize eder
3. **Erzak Listesi** — ürünler dolabına eklenir, miktarlar takip edilir
4. **Akıllı Bildirim** — son kullanma tarihi yaklaşan ürünler için push bildirimi

## Öne Çıkan Özellikler

- 🧾 **Fiş OCR** — GPT-4o Vision ile market fişinden ürünleri otomatik tanıyıp erzak listesine ekler; manuel giriş gerekmez
- ⏰ **Son kullanma tahmini** — ürün kategorisine ve saklama koşullarına göre tarih tahmini, bozulmadan önce uyarı
- 🍳 **AI tarif önerisi** — dolaptaki malzemelere göre tarif önerir; bitmek üzere olan malzemeleri önceliklendirir
- 📊 **Tüketim analizi** — tüketim alışkanlıklarını analiz ederek alışveriş planlamaya yardımcı olur

## Teknik Kararlar

**Kanonik malzeme eşleştirme** — "Domates", "Domates (1kg)", "domates salkım" gibi farklı fiş çıktılarını tek bir kanonik ürüne indirgeyen eşleştirme motoru; AI çıktısının tutarsızlığı veri modelinde çözülür.

**4 katmanlı AI doğrulama** — GPT-4o'nun fiş/tarif çıktıları uygulamaya yansımadan önce format, birim dönüşümü, tutarlılık ve güvenlik katmanlarından geçer.

**Clean Architecture** — domain / data / presentation katmanlarına ayrılmış Flutter yapısı; Riverpod ile durum yönetimi, iş mantığı UI'dan tamamen izole.

**İyimser güncelleme (optimistic UI)** — erzak işlemleri anında arayüze yansır, sunucu hatasında otomatik geri alınır.

## Mimari

```
Flutter (Riverpod, Clean Architecture)          Next.js Admin Dashboard
        │                                              │
        └──────────────┬───────────────────────────────┘
                       │
                   Supabase
                     ├── PostgreSQL (RLS) — 28 migration
                     ├── Edge Functions (TypeScript)
                     └── pg_cron (zamanlanmış görevler)
                       │
        OpenAI GPT-4o · Google ML Kit OCR · Firebase FCM
```

## Teknolojiler

| Katman | Teknoloji |
|---|---|
| Mobil | Flutter, Dart, Riverpod, Go Router, Freezed |
| Backend | Supabase (PostgreSQL + RLS, Edge Functions, pg_cron) |
| AI / OCR | OpenAI GPT-4o, Google ML Kit |
| Bildirim | Firebase Cloud Messaging |
| Admin paneli | Next.js, TypeScript |
| Dağıtım | Codemagic CI → TestFlight |

---

<div align="center">
  <sub>Kurucu ortak & geliştirici: <a href="https://egebo.github.io">Egemen Bozca</a></sub>
</div>
