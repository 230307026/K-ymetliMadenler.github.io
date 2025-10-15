# 🤖 Copilot Prompts — Kıymetli Madenler & Döviz Takip Projesi

Bu dosya, **Visual Studio Code + GitHub Copilot** ile proje üretimi ve geliştirmesi için kullanılacak hazır prompt talimatlarını içerir.  
Aşağıdaki yönergeleri doğrudan Copilot’a yazabilir veya komut paletinde (Ctrl+I) kullanabilirsin.

---

## 🧱 1. Başlangıç — React Bileşeni Oluştur

**Prompt:**

> Create a React component named `GoldRates` that fetches live gold (XAU), silver (XAG), and currency (USD, EUR, IQD, JOD, BHD, KWD) prices from `https://api.exchangerate.host`.  
> The component should:
>
> - Auto-refresh every 60 seconds.  
> - Display gold and silver ounce prices in TRY.  
> - Calculate 24k and 22k gold per gram.  
> - Calculate quarter, half, full, and ata gold prices using standard weights (1.754g, 3.508g, 7.00g, 7.216g).  
> - Show live USD, EUR, and selected dinar rates versus TRY.  
> - Include a dropdown for dinar selection.  
> - Be styled using Tailwind CSS with rounded cards, shadows, and grid layout.  
> - Include a note section with data source and last update time.  
> Write clean, readable code with Turkish labels and comments.

---

## 🎨 2. Tasarım Geliştirme

**Prompt:**

> Enhance the existing gold and currency dashboard with a minimal financial theme using Tailwind CSS.  
> Add section titles, icons, padding, and spacing improvements.  
> Use gold tones (`#D4AF37`) and dark gray for contrast.  
> Ensure the design is responsive and elegant on mobile.

---

## 🧮 3. Hesaplama Mantığı

**Prompt:**

> Add functions to calculate gold prices by karat and coin type.  
> Implement helper functions like `gram24kTRY()`, `karatPricePerGram()`, and `coinPrice(type, karat)` using the given weights.  
> Display each result with Turkish labels and two decimal formatting.

---

## 📊 4. Grafik Entegrasyonu

**Prompt:**

> Add a Recharts line chart below the gold price section.  
> Display the last 30 days of XAU/TRY values (mock or static data).  
> Include tooltip, legend, and responsive layout.  
> Use a subtle gold line color and clean grid.

---

## 🔔 5. Uyarı (Alert) Sistemi

**Prompt:**

> Add a price alert feature: when the 24k gold price per gram exceeds a user-defined threshold, show a toast notification using Shadcn UI or a custom Tailwind alert box.  
> Include an input field for the alert value and a toggle to enable/disable alerts.

---

## ⚙️ 6. API Hatalarını Yönetme

**Prompt:**

> Implement basic error handling for API requests.  
> Show a fallback message like “Veri alınamadı” if fetching fails.  
> Use a retry button that triggers refetch manually.  
> Ensure the UI remains stable when API errors occur.

---

## 🧭 7. UI Düzeni ve Grid Yapısı

**Prompt:**

> Redesign the layout using a responsive 2-column grid on desktop and single-column on mobile.  
> Each data section (Altın, Döviz, Hesaplama) should be in its own card with rounded corners and soft shadows.  
> Include spacing (`p-4`, `m-2`) and section headings with gold accents.

---

## 🧠 8. Ek Özellikler (İleri Seviye)

**Prompt:**

> Add optional features such as:  
> - A dark/light mode toggle.  
> - Local storage for user preferences (selected dinar type).  
> - A footer with data source link and project credits.  
> Make sure everything is responsive and accessible.

---

## 🧾 9. Türkçe Etiketler ve Açıklamalar

**Prompt:**

> Replace all UI texts and comments with Turkish labels.  
> Example: “Altın (XAU 1 troy ounce):” → “Altın (Ons) Fiyatı (TRY)”.  
> Ensure variable names remain English for readability, but interface texts are fully localized.

---

## 💾 10. Son Rötuşlar ve Optimizasyon

**Prompt:**

> Refactor the code for clarity and modularity.  
> Move repetitive logic (fetching, formatting) into utility functions.  
> Add PropTypes or TypeScript types if possible.  
> Optimize re-renders and cleanup intervals properly in `useEffect`.

---

### ✨ Notlar

- Bu prompt’lar Copilot’a **tek tek** verilmeli.  
- Dilersen hepsini sırayla kullanarak projeyi katmanlı biçimde geliştirebilirsin.  
- Kodlama dili: **React + JavaScript (Tailwind CSS)**  
- Tüm metinler Türkçe, değişkenler İngilizce olmalı.

---

**Hazırlayan:** GPT-5 (ChatGPT)  
**Kullanım:** Visual Studio Code + GitHub Copilot  
**Yıl:** 2025  
