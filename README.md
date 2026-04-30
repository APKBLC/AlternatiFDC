# 🎙️ Sesli Sohbet Uygulaması

Discord benzeri, tamamen ücretsiz sesli sohbet uygulaması.

---

## 🚀 Kurulum Adımları (Sırayla Yap)

### Adım 1 — GitHub Hesabı Aç (ücretsiz)
1. https://github.com adresine git
2. "Sign up" butonuna tıkla, ücretsiz hesap aç
3. E-posta adresinle kaydol

---

### Adım 2 — LiveKit Cloud Hesabı Aç (ücretsiz, kredi kartı gerekmez)
1. https://livekit.io/cloud adresine git
2. "Start for free" butonuna tıkla
3. GitHub hesabınla giriş yap
4. Proje oluştur → proje adı ver (ör: sesli-sohbet)
5. Oluşturulan projenin **Settings** sayfasına git
6. Şu 3 bilgiyi bir yere not et:
   - **API Key** (APInizin_anahtari gibi görünür)
   - **API Secret** (uzun bir kod)
   - **WebSocket URL** (wss://... ile başlar)

---

### Adım 3 — Kodu GitHub'a Yükle
1. https://github.com/new adresine git
2. Repository name: `sesli-sohbet` yaz
3. "Public" seç → "Create repository" tıkla
4. Açılan sayfada "uploading an existing file" linkine tıkla
5. Şu dosyaları sürükle-bırak yükle:
   - `package.json`
   - `server/index.js` (önce server klasörü oluştur)
   - `public/index.html` (önce public klasörü oluştur)
   - `.gitignore`
6. "Commit changes" tıkla

---

### Adım 4 — Render.com'da Yayınla (ücretsiz)
1. https://render.com adresine git
2. "Get Started for Free" → GitHub hesabınla giriş yap
3. "New +" → "Web Service" seç
4. GitHub reposunu bağla (`sesli-sohbet` reposunu seç)
5. Ayarlar:
   - **Name:** sesli-sohbet
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Plan:** Free seç
6. "Environment Variables" bölümüne git, şunları ekle:
   ```
   LIVEKIT_API_KEY     = (LiveKit'ten aldığın API Key)
   LIVEKIT_API_SECRET  = (LiveKit'ten aldığın Secret)
   LIVEKIT_URL         = (LiveKit'ten aldığın wss://... URL)
   ```
7. "Create Web Service" tıkla
8. 2-3 dakika bekle → sana bir link verir: `https://sesli-sohbet-xxxx.onrender.com`

---

### Adım 5 — Arkadaşlarınla Paylaş
1. Render'ın verdiği linki kopyala
2. WhatsApp/Telegram/SMS ile arkadaşlarına gönder
3. Herkes aynı linke giriyor:
   - Kullanıcı adı giriyor
   - Oda adı giriyor (aynı oda adını yazın!)
   - "Odaya Katıl" tıklıyor
4. Sesli konuşmak için "🔊 Genel Ses" kanalına tıklıyorsunuz

---

## ✅ Özellikler
- Gerçek zamanlı sesli sohbet (WebRTC)
- Metin mesajlaşma
- Sesli kanalda kimin olduğunu görme
- Mikrofon açma/kapama
- Sesi tamamen kapatma (deafen)
- Kim konuşuyor göstergesi

## 🆓 Neden Ücretsiz?
- **GitHub:** Ücretsiz kod barındırma
- **LiveKit Cloud:** Ayda 50.000 dakika ücretsiz (arkadaş grubu için fazlası)
- **Render.com:** Ücretsiz web servisi (750 saat/ay)

## ❓ Sorun Yaşarsan
Her adımda takılırsan Claude'a sor: "X adımında şu hatayı aldım, ne yapmalıyım?"
