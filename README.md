# 💰 Kıymetli Madenler ve Döviz Canlı Takip Platformu

Bu proje, **React** tabanlı olarak geliştirilen; **altın, gümüş ve döviz fiyatlarını** canlı biçimde gösteren bir web uygulamasıdır.  
Uygulama, **gram ve ziynet türü altın fiyatlarını (çeyrek, yarım, tam, ata, 22 ayar, 24 ayar)** otomatik hesaplar ve kullanıcıya sade, modern bir arayüz sunar.

---

## 🎯 Proje Amacı

- Güncel **altın, gümüş, USD, EUR ve dinar** (IQD, JOD, BHD, KWD) fiyatlarını gerçek zamanlı göstermek  
- Altın türlerine göre **otomatik fiyat hesaplama** yapmak  
- **Modern, responsive (mobil uyumlu)** bir finans dashboard arayüzü oluşturmak  

---

## ⚙️ Teknolojiler

- **React (Vite veya Create React App)**
- **Tailwind CSS** (UI için)
- **exchangerate.host API** (ücretsiz canlı döviz ve metal fiyatları)
- **JavaScript / JSX**

---

## 🧩 Özellikler

- 🔄 Gerçek zamanlı veri güncellemesi (her 60 saniyede bir)
- 💰 Altın hesaplamaları:
  - 24 ayar gram = XAU fiyatı / 31.1034768  
  - 22 ayar gram = (22/24) * 24 ayar fiyat  
  - Çeyrek, yarım, tam, ata hesaplamaları ağırlık bazlı
- 💵 Döviz oranları:
  - USD, EUR ve seçilen Dinar türü → TRY dönüşümü
- 📱 Responsive tasarım (mobil ve masaüstü)

---

## 🧠 Copilot Prompt / Instruction

Bu bölümü **Visual Studio Code** içinde Copilot’a yönlendirebilirsin.  
Yeni dosya oluştururken veya komut paletinden Copilot’a “generate” dediğinde bu talimatı kullan.

### 🔹 Copilot Prompt (İlk dosyayı oluşturmak için)

> 💬 **Prompt:**
>
> “Create a React component named `GoldRates` that fetches live gold (XAU), silver (XAG), and currency (USD, EUR, IQD, JOD, BHD, KWD) prices from `https://api.exchangerate.host`.  
> The component should:
> - Auto-refresh every 60 seconds  
> - Display gold and silver ounce prices in TRY  
> - Calculate 24k and 22k gold per gram  
> - Calculate quarter, half, full, and ata gold prices using standard weights (1.754g, 3.508g, 7.00g, 7.216g)  
> - Show live USD, EUR, and selected dinar rates versus TRY  
> - Include a dropdown for dinar selection  
> - Be styled using Tailwind CSS with rounded cards, shadows, and grid layout  
> - Include a note section with data source and last update time.  
> Write clean, readable code with Turkish labels and comments.”


### 🔹 Copilot Prompt (Tasarım geliştirme için)

> 💬 **Prompt:**
>
> “Enhance the existing gold and currency dashboard with a minimal financial theme using Tailwind CSS.  
> Add headings, small icons, and spacing improvements for readability.  
> Use gold tones (`#D4AF37`) and dark gray for contrast.  
> Ensure the design is responsive and elegant on mobile.”

---

## 📦 Kurulum

```bash
# Yeni React projesi oluştur
npm create vite@latest altin-doviz-takip -- --template react
cd altin-doviz-takip

# Tailwind kur
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# tailwind.config.js dosyasında içerikleri ayarla
# content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"]

# styles.css dosyasına aşağıdakini ekle:
# @tailwind base;
# @tailwind components;
# @tailwind utilities;

# Projeyi başlat
npm run dev
```

---

## 📁 Dosya Yapısı

```
src/
 ├─ components/
 │   └─ GoldRates.jsx
 ├─ App.jsx
 ├─ main.jsx
 ├─ index.css
```

---

## 🔗 API Kullanımı

Veriler [exchangerate.host](https://exchangerate.host) üzerinden çekilmektedir.

Örnek sorgular:
- `https://api.exchangerate.host/convert?from=XAU&to=TRY`
- `https://api.exchangerate.host/convert?from=XAG&to=TRY`
- `https://api.exchangerate.host/latest?base=USD&symbols=TRY,EUR,IQD,JOD,BHD,KWD`

---

## 🧮 Altın Türleri ve Ağırlıklar

| Tür            | Ağırlık (gr) | Açıklama            |
|----------------|--------------|---------------------|
| Gram Altın     | 1.000        | Saf altın (baz)     |
| Çeyrek Altın   | 1.754        | Kulpsuz çeyrek      |
| Yarım Altın    | 3.508        | 2x çeyrek           |
| Tam Ziynet     | 7.000        | Standart ziynet     |
| Ata Altın      | 7.216        | Cumhuriyet altını   |

---

## 🎨 Tasarım Rehberi

- **Ana renk:** #D4AF37  
- **Yardımcı renk:** #2E2E2E  
- **Font:** Inter / Poppins  
- **Tasarım:** Kart tabanlı, gölgeli, sade grid düzeni  
- **Tema:** Finansal Dashboard  

---

## 🧭 Kullanıcı Akışı

1. Ana sayfada canlı XAU, XAG fiyatlarını görür  
2. USD, EUR ve seçilen dinar kurunu izler  
3. Altın türleri (22/24 ayar, çeyrek, yarım, tam, ata) fiyatlarını kontrol eder  
4. Son güncelleme saatini görüntüler  

---

## 🧱 Geliştirme Fikirleri

- 📊 30 günlük fiyat grafiği (Recharts ile)
- 🔔 Fiyat uyarı sistemi
- 💾 Sunucu (Node/Express) proxy katmanı ekleme
- 🌐 Çoklu dil desteği (TR / EN)

---

## 📝 Lisans

MIT © 2025 — Serbest kullanım ve geliştirme amacıyla hazırlanmıştır.

---

## ✨ Hazırlayan

**Proje Tanımı:** GPT-5 (ChatGPT)  
**Geliştirici:** [Senin adın]  
**Editör:** Visual Studio Code + GitHub Copilot  
