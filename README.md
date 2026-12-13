# Tarayıcı Eklentisi (Browser Extension) Nasıl Yapılır?

Bu rehber, Github'da paylaşabileceğin şekilde **Chrome**, **Firefox** ve **Tampermonkey** ile eklenti/userscript oluşturmayı adım adım anlatır.  
Ayrıca diğer yöntemleri de kısaca karşılaştırır.

> **Güncellik:** 2026 itibarıyla yeni eklentiler **Manifest V3** kullanmak zorundadır (özellikle Chrome). Bu rehber MV3 odaklıdır.

---

## İçindekiler

1. [Eklenti Türleri Karşılaştırması](#1-eklenti-türleri-karşılaştırması)
2. [Chrome Eklentisi (Manifest V3)](#2-chrome-eklentisi-manifest-v3)
3. [Firefox Eklentisi (WebExtension)](#3-firefox-eklentisi-webextension)
4. [Tampermonkey / Userscript](#4-tampermonkey--userscript)
5. [Diğer Alternatifler](#5-diğer-alternatifler)
6. [Github'da Paylaşma](#6-githubda-paylaşma)
7. [İyi Uygulamalar & İpuçları](#7-iyi-uygulamalar--ipuçları)

---

## 1. Eklenti Türleri Karşılaştırması

| Özellik                    | Chrome Extension | Firefox Extension | Tampermonkey Userscript |
|---------------------------|------------------|-------------------|--------------------------|
| Kurulum                   | Chrome Web Store / unpacked | AMO / temporary   | Tampermonkey üzerinden  |
| İzin sistemi              | Güçlü (permissions) | Güçlü            | Daha hafif (`@grant`)   |
| Arka plan (background)    | Service Worker   | Service Worker / Event Page | Yok (sayfa bazlı)     |
| Popup / Options sayfası   | Var              | Var               | Yok                      |
| Yayınlama                 | Chrome Web Store | addons.mozilla.org| GreasyFork / GitHub     |
| Geliştirme kolaylığı      | Orta             | Orta              | Çok kolay                |
| Güç                       | En güçlü         | Çok güçlü         | Sayfa manipülasyonu için yeterli |

**Kısa öneri:**
- Ciddi, mağazada yayınlanacak bir şey → **Chrome + Firefox** (WebExtension)
- Hızlı kişisel araç / tek site iyileştirmesi → **Tampermonkey**

---

## 2. Chrome Eklentisi (Manifest V3)

### 2.1 Proje Yapısı

```
my-extension/
├── manifest.json
├── background.js          # Service Worker
├── content.js             # Sayfaya enjekte edilen script
├── popup/
│   ├── popup.html
│   ├── popup.css
│   └── popup.js
├── icons/
│   ├── icon16.png
│   ├── icon48.png
│   └── icon128.png
└── README.md
```

### 2.2 manifest.json (Minimal Örnek)

```json
{
  "manifest_version": 3,
  "name": "Örnek Eklenti",
  "version": "1.0.0",
  "description": "Basit bir Chrome eklentisi örneği.",
  "icons": {
    "16": "icons/icon16.png",
    "48": "icons/icon48.png",
    "128": "icons/icon128.png"
  },
  "action": {
    "default_popup": "popup/popup.html",
    "default_icon": {
      "16": "icons/icon16.png",
      "48": "icons/icon48.png"
    },
    "default_title": "Eklentiyi Aç"
  },
  "background": {
    "service_worker": "background.js"
  },
  "content_scripts": [
    {
      "matches": ["https://*.example.com/*"],
      "js": ["content.js"],
      "run_at": "document_idle"
    }
  ],
  "permissions": [
    "storage",
    "activeTab"
  ],
  "host_permissions": [
    "https://*.example.com/*"
  ]
}
```

### 2.3 background.js (Service Worker)

```js
// Service Worker - arka planda çalışır, ihtiyaç duyulunca uyanır
chrome.runtime.onInstalled.addListener(() => {
  console.log("Eklenti yüklendi!");
});

// Mesaj dinleme örneği
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.type === "GET_DATA") {
    sendResponse({ data: "Merhaba content script!" });
  }
  return true; // Asenkron yanıt için
});
```

### 2.4 content.js

```js
// Sayfa üzerinde çalışan script
console.log("Content script yüklendi:", window.location.href);

// Örnek: Sayfaya buton ekleme
const btn = document.createElement("button");
btn.textContent = "Eklenti Butonu";
btn.style.cssText = "position:fixed;bottom:20px;right:20px;z-index:9999;padding:10px;";
btn.onclick = () => alert("Merhaba!");
document.body.appendChild(btn);
```

### 2.5 popup/popup.html

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <style>
    body { width: 250px; padding: 12px; font-family: system-ui; }
    button { width: 100%; padding: 8px; }
  </style>
</head>
<body>
  <h3>Örnek Eklenti</h3>
  <button id="actionBtn">Bir şey yap</button>
  <script src="popup.js"></script>
</body>
</html>
```

### 2.6 Yükleme (Geliştirme)

1. Chrome'da `chrome://extensions` adresine git
2. Sağ üstten **Geliştirici modu**'nu aç
3. **Paketlenmemiş öğe yükle** → proje klasörünü seç
4. Değişiklik yaptığında sağ üstteki yenile butonuna bas

### 2.7 Yayınlama

- [Chrome Web Store Developer Dashboard](https://chrome.google.com/webstore/devconsole)
- Tek seferlik kayıt ücreti vardır
- ZIP olarak paketleyip yükle

---

## 3. Firefox Eklentisi (WebExtension)

Firefox de WebExtensions API kullanır. Chrome ile büyük ölçüde aynıdır, ancak bazı farklar vardır.

### 3.1 manifest.json Farkları

```json
{
  "manifest_version": 3,
  "name": "Örnek Eklenti",
  "version": "1.0.0",
  "description": "Basit bir Firefox eklentisi örneği.",
  "icons": {
    "48": "icons/icon48.png",
    "96": "icons/icon96.png"
  },
  "action": {
    "default_popup": "popup/popup.html",
    "default_icon": "icons/icon48.png"
  },
  "background": {
    "scripts": ["background.js"],
    "type": "module"
  },
  "content_scripts": [
    {
      "matches": ["*://*.example.com/*"],
      "js": ["content.js"]
    }
  ],
  "permissions": ["storage", "activeTab"],
  "host_permissions": ["*://*.example.com/*"],
  "browser_specific_settings": {
    "gecko": {
      "id": "ornek-eklenti@seninadi.com",
      "strict_min_version": "109.0"
    }
  }
}
```

> **Önemli:** Firefox için `browser_specific_settings.gecko.id` zorunludur (AMO'ya yüklerken).

### 3.2 API Namespace

Firefox hem `browser.*` hem de `chrome.*` destekler.  
Cross-browser yazmak için şu polyfill önerilir:

```js
// background.js veya content.js başında
const api = typeof browser !== "undefined" ? browser : chrome;
```

veya `webextension-polyfill` paketini kullan.

### 3.3 Geliştirme Sırasında Yükleme

1. Firefox'ta `about:debugging#/runtime/this-firefox` adresine git
2. **Geçici Eklenti Yükle…** butonuna tıkla
3. `manifest.json` dosyasını seç

> Not: Geçici eklentiler tarayıcı kapanınca silinir. Kalıcı test için imzalı unlisted sürüm veya Developer Edition kullanabilirsin.

### 3.4 Yayınlama

- [addons.mozilla.org (AMO)](https://addons.mozilla.org/developers/)
- Ücretsiz
- Otomatik ve manuel inceleme süreçleri vardır

---

## 4. Tampermonkey / Userscript

Tampermonkey (veya Violentmonkey, Greasemonkey) ile yazılan scriptler, gerçek eklenti değildir. Sayfa içine JavaScript enjekte ederler. En hızlı yöntemdir.

### 4.1 Yeni Script Oluşturma

1. Tampermonkey ikonuna tıkla → **Create a new script**
2. Açılan editörde metadata bloğunu düzenle

### 4.2 Temel Metadata + Örnek

```js
// ==UserScript==
// @name         Örnek Userscript
// @namespace    https://github.com/kullaniciadi
// @version      1.0.0
// @description  Sayfaya buton ekler
// @author       Senin Adın
// @match        https://*.example.com/*
// @icon         https://www.google.com/s2/favicons?sz=64&domain=example.com
// @grant        none
// @run-at       document-idle
// ==/UserScript==

(function () {
  "use strict";

  // Sayfa tamamen yüklendikten sonra çalışır
  const btn = document.createElement("button");
  btn.textContent = "Userscript Aktif";
  btn.style.cssText = `
    position: fixed;
    bottom: 20px;
    right: 20px;
    z-index: 99999;
    padding: 10px 16px;
    background: #2563eb;
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-size: 14px;
  `;
  btn.onclick = () => alert("Merhaba Userscript!");
  document.body.appendChild(btn);
})();
```

### 4.3 Sık Kullanılan Metadata Direktifleri

| Direktif          | Açıklama                                      |
|-------------------|-----------------------------------------------|
| `@name`           | Script adı                                    |
| `@namespace`      | Benzersiz kimlik (genelde Github URL)         |
| `@version`        | Sürüm                                         |
| `@match`          | Çalışacağı URL'ler (tercih edilen)            |
| `@include`        | Eski stil eşleşme                             |
| `@exclude`        | Hariç tutulacak URL'ler                       |
| `@grant`          | GM_* API'leri (`none`, `GM_setValue` vb.)     |
| `@run-at`         | `document-start` / `document-end` / `document-idle` |
| `@require`        | Harici kütüphane (jQuery vb.)                 |
| `@updateURL`      | Otomatik güncelleme için                      |
| `@downloadURL`    | İndirme adresi                                |

### 4.4 Yaygın GM API'leri (`@grant` ile)

```js
// @grant        GM_setValue
// @grant        GM_getValue
// @grant        GM_xmlhttpRequest
// @grant        GM_notification
```

Örnek kullanım:

```js
GM_setValue("ayar", "değer");
const deger = GM_getValue("ayar", "varsayılan");
```

### 4.5 Dinamik İçerik İçin MutationObserver

Birçok modern site SPA olduğu için elementler sonradan gelir:

```js
const observer = new MutationObserver(() => {
  const hedef = document.querySelector(".hedef-element");
  if (hedef && !hedef.dataset.islenmis) {
    hedef.dataset.islenmis = "true";
    // işlem yap
  }
});

observer.observe(document.body, { childList: true, subtree: true });
```

### 4.6 Paylaşım

- [GreasyFork](https://greasyfork.org/) (en popüler)
- [OpenUserJS](https://openuserjs.org/)
- Doğrudan Github'da `.user.js` uzantısıyla paylaş (kullanıcılar "Raw" linkinden yükleyebilir)

---

## 5. Diğer Alternatifler

| Yöntem                  | Açıklama                                      | Ne zaman tercih edilir?          |
|-------------------------|-----------------------------------------------|----------------------------------|
| **Microsoft Edge**      | Chromium tabanlı → Chrome eklentisi neredeyse birebir çalışır | Edge kullanıcıları için         |
| **Opera / Brave / Vivaldi** | Chromium tabanlı                             | Aynı kod                        |
| **Safari**              | Apple'ın kendi sistemi + WebExtension desteği | macOS/iOS hedefi varsa          |
| **Violentmonkey**       | Açık kaynak userscript yöneticisi             | Tampermonkey alternatifi        |
| **Greasemonkey**        | Eski ama hâlâ yaşayan Firefox odaklı          | Sadece Firefox + eski kod tabanı |
| **Bookmarklet**         | Tek satırlık JS, yer imi olarak kaydedilir    | Çok basit tek seferlik işlemler |
| **Stylus / Stylish**    | Sadece CSS enjekte eder                       | Görsel değişiklikler            |

**Cross-browser (Chrome + Firefox + Edge) tek kod:**
- `webextension-polyfill` kullan
- `browser.*` namespace'ini tercih et
- Manifest'te hem Chrome hem Firefox gereksinimlerini karşıla

---

## 6. Github'da Paylaşma

Önerilen repo yapısı:

```
my-extension/
├── README.md                 # Bu rehber gibi açıklayıcı
├── LICENSE                   # MIT önerilir
├── manifest.json
├── background.js
├── content.js
├── popup/
├── icons/
├── screenshots/              # Mağaza ve README için
└── .gitignore
```

### README.md için önerilen bölümler

```markdown
# Eklenti Adı

Kısa açıklama.

## Kurulum

### Chrome
1. ...
2. ...

### Firefox
1. ...

### Userscript (Tampermonkey)
[Install](raw link)

## Özellikler
- ...

## Geliştirme
...

## Lisans
MIT
```

### Userscript için özel

Dosya adını `script-adi.user.js` yap.  
Github'da "Raw" butonuna basıldığında çıkan linki `@updateURL` ve `@downloadURL` olarak kullanabilirsin.

---

## 7. İyi Uygulamalar & İpuçları

1. **İzinleri minimum tut**  
   Kullanıcı ne kadar az izin istersen o kadar güvenir.

2. **Service Worker'ı hafif tut**  
   MV3'te background sürekli çalışmaz. Kalıcı veri için `chrome.storage` kullan.

3. **Content script izolasyonu**  
   Sayfa JS'i ile çakışmaması için dikkatli ol (shadow DOM, unique class isimleri vb.).

4. **Hata ayıklama**
   - Chrome: `chrome://extensions` → "service worker" linkine tıkla
   - Firefox: `about:debugging` → Inspect
   - Userscript: Tarayıcı konsolu + Tampermonkey log'ları

5. **Güncelleme**
   - Eklentilerde mağaza otomatik günceller
   - Userscript'te `@updateURL` kullan

6. **Güvenlik**
   - Kullanıcı verisi topluyorsan açıkça belirt
   - Uzaktan kod çalıştırma (eval, remote script) Manifest V3'te yasaktır

---

## Kaynaklar

- [Chrome Extensions Docs](https://developer.chrome.com/docs/extensions/)
- [MDN WebExtensions](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions)
- [Firefox Extension Workshop](https://extensionworkshop.com/)
- [Tampermonkey Documentation](https://www.tampermonkey.net/documentation.php)
- [GreasyFork](https://greasyfork.org/)

---

**Hazırlayan:** Bu rehber Github'da paylaşılmak üzere hazırlanmıştır.  
İstersen belirli bir eklenti fikrine göre örnek kodları da genişletebilirim.
# Tarayici-Eklenti-Rehberi