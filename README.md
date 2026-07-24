# sbyicgiyim.com — İç Giyim Mağaza Sitesi

Tek bir HTML dosyasından oluşan, GitHub Pages üzerinde çalışacak iç giyim mağaza sitesi.
Mağaza (vitrin) ve yönetim paneli **aynı dosyanın içinde**; yönetim paneline
`#admin` adresiyle erişilir. Kategoriler, ürün kataloğu, sepet ve
**WhatsApp üzerinden sipariş hattı** içerir.

## Tek dosya

```
sbyicgiyim/
└── index.html   → mağaza + yönetim paneli (hepsi bu dosyada)
```

Yüklenecek **tek dosya** bu olduğu için klasör/yol karışıklığından kaynaklanan
"site bozuk görünüyor" sorunları artık mümkün değil.

## GitHub Pages'e yayınlama

1. Deponuzdaki (`nitratex19/narin` ya da yeni bir depo) **tüm eski dosyaları silin**
   (eski `index.html`, `admin.html`, varsa `assets` klasörü).
2. Bu yeni `index.html` dosyasını deponun **kök dizinine** yükleyin.
3. **Settings → Pages** bölümünden yayın kaynağının `main` dalı / kök `/` olduğunu
   doğrulayın.
4. 2-3 dakika bekleyip siteyi **gizli pencerede** (Ctrl+Shift+N) açın.

## Yönetim paneline erişim

- Mağaza sayfasındaki ⚙ simgesine tıklayın, **veya**
- Adres çubuğuna doğrudan `https://sizin-adresiniz/#admin` yazın
- Varsayılan parola: **sby2026** (panelde "Parola" sekmesinden değiştirin)

## Kalıcı veri güncelleme mantığı

Bu site tamamen statiktir — sunucu veritabanı yoktur. Yönetim panelinden yaptığınız
değişiklikler (ürün ekleme, fiyat güncelleme vb.) tarayıcınızın `localStorage`'ına
yazılır ve **sadece o tarayıcıda görünür**. Değişiklikleri herkes için kalıcı yapmak için:

1. Panelde **"Yayınla / Dışa Aktar"** sekmesine gidin → **"Kodu Kopyala"**.
2. `index.html` dosyasını açıp içindeki `const SBY_SEED = {...}` bloğunu bu kodla
   değiştirin.
3. GitHub'a commit + push edin (ya da GitHub web arayüzünden dosyayı düzenleyip
   doğrudan commit edin).

## Marka bilgileri

- Marka adı: **sbyicgiyim.com**
- Konum: **Manavgat, Antalya**
- Telefon / WhatsApp: **0533 418 01 07**

Bu bilgileri panelde **Marka Ayarları** sekmesinden istediğiniz zaman güncelleyebilirsiniz.

## WhatsApp sipariş hattı

Müşteri sepeti doldurup ad/telefon/adres bilgilerini girdikten sonra
**"WhatsApp'tan Sipariş Ver"** butonuna bastığında, sipariş detaylarını içeren
hazır bir mesajla WhatsApp açılır.

## Görselleri değiştirme

Varsayılan ürün/kategori görselleri yer tutucudur. Yönetim Paneli → Ürünler →
ürün formunda **"Görsel URL"** alanına link yapıştırın veya **"Bilgisayardan Yükle"**
ile doğrudan fotoğraf seçin.
