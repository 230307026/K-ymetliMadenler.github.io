# 🤖 copilot-instructions.md — Kıymetli Madenler & Döviz Takip Uygulaması

## 🎯 Amaç

Bu proje, **React + Tailwind CSS** tabanlı, **kıymetli madenler ve döviz kurları** üzerine canlı veri gösteren bir web uygulamasıdır.  
Copilot, bu dosyadaki yönergelere göre kod üretmeli, tasarımı Tailwind ile oluşturmalı ve tüm kullanıcı arayüzü Türkçe olmalıdır.

---

## 🧱 Genel Kurallar

1. Kod dili: **JavaScript (React JSX)**
2. Stil: **Tailwind CSS**
3. Veriler: **exchangerate.host API** üzerinden alınacak.
4. Kullanıcı arayüzündeki tüm metinler **Türkçe**, değişken isimleri **İngilizce** olmalı.
5. Kod okunabilir, yorumlarla açıklanmış ve fonksiyonel olmalı.
6. Her veri çekimi `fetch()` ile yapılmalı, `useEffect` içinde otomatik yenilenmeli.
7. Her 60 saniyede bir veri yenileme (interval) işlemi tanımlanmalı.
8. Hatalar kullanıcıya gösterilmeli (“Veri alınamadı, tekrar deneyin” mesajı).

---

## ⚙️ Veri Kaynakları

Kullanılacak API uç noktaları:

- Altın (XAU) → TRY:  
  `https://api.exchangerate.host/convert?from=XAU&to=TRY`
- Gümüş (XAG) → TRY:  
  `https://api.exchangerate.host/convert?from=XAG&to=TRY`
- Dövizler (USD, EUR, IQD, JOD, BHD, KWD):  
  `https://api.exchangerate.host/latest?base=USD&symbols=TRY,EUR,IQD,JOD,BHD,KWD`

Copilot, bu verileri `fetch()` kullanarak çekmeli ve React `useState` ile saklamalı.

---

## 💰 Hesaplamalar

Aşağıdaki altın türleri hesaplanmalıdır:

| Tür | Formül | Ağırlık (gr) |
|-----|---------|--------------|
| 24 Ayar Gram | XAU / 31.1034768 | 1.000 |
| 22 Ayar Gram | 24 Ayar * (22/24) | 1.000 |
| Çeyrek Altın | 24 Ayar * 1.754 / 31.1034768 | 1.754 |
| Yarım Altın | 24 Ayar * 3.508 / 31.1034768 | 3.508 |
| Tam Ziynet | 24 Ayar * 7.000 / 31.1034768 | 7.000 |
| Ata Altın | 24 Ayar * 7.216 / 31.1034768 | 7.216 |

Copilot, bu hesaplamaları ayrı fonksiyonlarla (`calculateGoldPrice()`, `calculateCoinPrice()`) yapsın.

---

## 🎨 Tasarım Talimatları

Copilot aşağıdaki stil ilkelerine uymalı:

- Ana renk: `#D4AF37` (Altın tonu)
- Yardımcı renk: `#2E2E2E` (Koyu gri)
- Font: `Inter`, `Poppins`
- Layout: Grid tabanlı, `gap-4`, `p-4`
- Kartlar: `shadow-lg rounded-2xl bg-white`
- Responsive yapı:  
  - Mobil: Tek sütun (`grid-cols-1`)  
  - Masaüstü: İki sütun (`md:grid-cols-2`)
- Her kartın üst kısmında başlık (`<h2>`) ve alt kısmında veri bulunmalı.

---

## 📊 Görsel Elemanlar

Copilot aşağıdaki bileşenleri oluşturabilir:

- **Altın Fiyatları Kartı:**  
  XAU, 24 Ayar, 22 Ayar, Çeyrek, Yarım, Tam, Ata fiyatlarını gösterir.
- **Gümüş Fiyatı Kartı:**  
  XAG/TRY fiyatını gösterir.
- **Döviz Kurları Kartı:**  
  USD, EUR ve seçilen Dinar türünü (IQD, JOD, BHD, KWD) gösterir.
- **Veri Kaynağı & Güncelleme Zamanı:**  
  Sayfanın altında “Son Güncelleme: 15:42” gibi bir bilgi barı olmalı.

---

## 📈 Ek Özellikler

Copilot şu isteğe bağlı modülleri ekleyebilir:

1. **Recharts grafiği** — Son 30 günlük altın fiyat değişimi  
2. **Uyarı sistemi** — Kullanıcı belirlediği eşiği aşınca bildirim göster  
3. **Dark mode** — Tailwind’in `dark:` sınıfını kullan  
4. **Dropdown menü** — Dinar türü seçimi (varsayılan IQD)

---

## 🧠 Kod Yapısı Önerisi

```
src/
 ├─ components/
 │   ├─ GoldRates.jsx
 │   ├─ CurrencyRates.jsx
 │   ├─ MetalPrices.jsx
 │   └─ Utils/
 │       └─ calculations.js
 ├─ App.jsx
 ├─ main.jsx
 ├─ index.css
```

---

## 💬 Kullanıcı Arayüzü Metinleri

Tüm arayüz Türkçe olmalı. Örnek metinler:

| İngilizce | Türkçe |
|------------|----------|
| Gold Price | Altın Fiyatı |
| Silver Price | Gümüş Fiyatı |
| Last Update | Son Güncelleme |
| Exchange Rates | Döviz Kurları |
| Quarter Gold | Çeyrek Altın |
| Full Gold | Tam Ziynet Altın |
| Select Dinar Type | Dinar Türü Seçin |

---

## 🧾 Yorum Kuralları

Copilot kod içinde şu formatta yorumlar eklemelidir:

```js
// XAU (Altın) ons fiyatını TRY cinsine çevirir
// ve gram bazlı altın türleri hesaplamalarını yapar.
```

---

## 🧱 Kod Stili ve Kalite

- Fonksiyonlar küçük harfle başlamalı (`calculateGoldPrice`, `fetchData`).
- Kod modüler olmalı — her bileşen tek sorumluluk taşımalı.
- Uzun `useEffect` blokları yerine yardımcı fonksiyonlar kullanılmalı.
- API hatalarında “try/catch” yapısı zorunlu.

---

## ✅ Copilot’un Hedef Çıktısı

Tamamlanmış uygulama şunları sağlamalı:

1. Altın, gümüş ve döviz fiyatları **canlı olarak güncellenmeli**.  
2. Kullanıcı seçimine göre **dinar türü değiştirilebilmeli**.  
3. Fiyatlar **TRY cinsinden** net olarak gösterilmeli.  
4. Arayüz **mobil uyumlu** ve **altın tonlu temada** olmalı.  
5. Kod **okunabilir, modüler ve açıklamalı** olmalı.  

---

## ✨ Bilgi

**Proje:** Kıymetli Madenler ve Döviz Takip  
**Amaç:** Canlı fiyat takibi ve kullanıcı dostu finans dashboard’u  
**Hazırlayan:** GPT-5 (ChatGPT)  
**Editör:** Visual Studio Code + GitHub Copilot  
**Yıl:** 2025
