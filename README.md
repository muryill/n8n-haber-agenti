# 🤖 N8n Haber AI Agenti

TRT Haber RSS beslemesini çeken, yapay zeka ile özetleyen ve her sabah mail olarak gönderen otomatik haber bülteni sistemi.

## 📸 Workflow

![Workflow](workflow-screenshot.png)

## 🎯 Ne Yapar?

- Her sabah saat 08:00'de otomatik olarak çalışır
- TRT Haber son dakika RSS beslemesini çeker
- Google Gemini AI ile haberleri HTML formatında özetler
- Oluşturulan bülteni Gmail ile belirlenen adreslere gönderir

## 🔄 Workflow Adımları

Schedule Trigger → HTTP Request → AI Agent → Gmail

1. **Schedule Trigger** — Her gün sabah 08:00'de tetikler
2. **HTTP Request** — TRT Haber RSS beslemesini çeker
3. **AI Agent (Gemini)** — Haberleri şık HTML bültenine dönüştürür
4. **Gmail** — Bülteni mail olarak gönderir

## 🛠️ Kurulum

### Gereksinimler
- n8n (local veya cloud)
- Google Gemini API key
- Gmail hesabı (OAuth2)

### Adımlar

1. n8n'i kur ve başlat
2. `workflow.json` dosyasını n8n'e import et
3. Google Gemini API key'ini bağla
4. Gmail hesabını OAuth2 ile bağla
5. `sendTo` alanına kendi mail adresini yaz
6. Workflow'u aktif et

## 📧 Örnek Çıktı

Her haber için HTML formatında şık bir bülten oluşturulur.

## 🧠 Kullanılan Teknolojiler

- n8n (workflow otomasyon)
- Google Gemini 2.5 Flash
- TRT Haber RSS
- Gmail API (OAuth2)