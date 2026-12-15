# QR menü

Kafeler için telefonda açılan QR menü örneği (Nar Kahve demo).

## Yeni bir kafe için düzenleme

`index.html` içindeki `<script>` bölümünün başında:

- `ISLETME` — ad, slogan, açılış/kapanış saati, WhatsApp, Instagram, harita linki, adres, Wi‑Fi. Gerçek işletmede `ornek: false` yap.
- `MENU` — kategoriler ve ürünler: `[TR ad, EN ad, TR açıklama, EN açıklama, fiyat, etiketler, fotoğraf, kalori, alerjenler]`.
  - Etiketler: `pop` (popüler), `veg` (vejetaryen), `new` (yeni)
  - Fotoğraf yoksa `null` yaz.
  - Alerjen kodları: `g` gluten, `s` süt, `y` yumurta, `k` kuruyemiş, `su` susam, `so` soya
- `KAMPANYA` ve `GALERI` — kampanya kartları ve mekân fotoğrafları.

Fotoğraflar `img/` klasöründe, 800 px genişlikte `.webp`.

Örnek fotoğraflar Unsplash'tan alınmıştır (Unsplash Lisansı).
