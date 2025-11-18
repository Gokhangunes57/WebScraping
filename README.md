# WebScraping
##GÜN 1
# 1. HTML Nedir?

HTML (HyperText Markup Language):

Bir web sayfasının iskeletidir.

Tarayıcıya “ne var, nerede ve nasıl gösterilecek” bilgisini verir.

Web scraping yaparken veriyi HTML içinde bulursun (dinamik yüklenmediyse).

HTML'i anlamadan scraping mümkün değildir.

# 2. Temel HTML Tag’leri (Scraper Gözüyle Açıklama)
### 1. <div>

Blok element.

Sayfanın bölümlerini oluşturur.

Scraping: Ürün kartları, içerik blokları çoğunlukla buradadır.

### 2. <span>

Inline element.

Küçük metin parçaları için.

Scraping: Fiyat içindeki TL yazısı, ufak etiketler bu tag’dedir.

### 3. <a>

Link (anchor).

href → bağlantı adresi.

Scraping: Ürün linklerini, haber linklerini buradan alırsın.

### 4. <ul>, <ol>, <li>

Liste yapıları.

Scraping: Etiket listeleri, menüler, yorumlar.

### 5. Tablo Tag'leri

<table>, <thead>, <tbody>, <tr>, <td>, <th>

Scraping: Karşılaştırma tabloları ve veri listeleri.

### 6. <p>

Paragraf metni.

Scraping: Haber metinleri, açıklamalar.

### 7. <img>

Resim tag’i.

src → resim URL’si.

Scraping: Ürün görselleri.

### 8. <h1>–<h6>

Başlık etiketleri.

Scraping: Başlıklar genelde h1 veya h2 içindedir.

### 9. <form>, <input>, <button>

Form elemanları.

Scraping: Arama yapma, giriş formlarıyla etkileşim.

### 10. <meta> / <title>

Sayfa bilgileri.

Scraping: SEO verileri, sayfa başlığı.

# 3. Örnek HTML (Gerçekçi ve Scraper Odaklı)
<div class="product-card" id="p-123">
  <a class="pr-link" href="/product/123">
    <img src="https://example.com/img/123.jpg" alt="Kitap Adı"/>
    <h3 class="title">Yapay Zeka 101</h3>
  </a>
  <p class="author">Yazar: Ahmet Y.</p>
  <div class="price-box">
    <span class="old-price">129,90 TL</span>
    <span class="sale-price">79,90 TL</span>
  </div>
</div>


Bu HTML’den hangi verileri alırsın?

Ürün adı → h3.title

Resim linki → img["src"]

Ürün sayfası → a["href"]

Satış fiyatı → span.sale-price

# 4. DOM — Document Object Model Nedir?

DOM = Tarayıcının HTML’i ağaç yapısına dönüştürmüş hali.

Her HTML tag’i bir node olur.

Node’lar arasında parent / child / sibling ilişkileri vardır.

Örnek ağaç (üstteki kod için):

div.product-card
 ├─ a.pr-link
 │   ├─ img
 │   └─ h3.title ("Yapay Zeka 101")
 ├─ p.author
 └─ div.price-box
     ├─ span.old-price
     └─ span.sale-price


Web scraping’de önemi:
Doğru elementi seçmek için DOM ağacını anlamalısın.

# 5. class ve id Kullanımı
### id=""

Tekil olması gerekir.

Genelde güçlü bir seçicidir.

Ama bazı sitelerde dinamik olabilir → güvenilir olmayabilir.

### class=""

Birden fazla elementte bulunabilir.

En çok kullanılan seçicidir.

CSS selector ile hedef alırken kullanırsın: .price, .product-card, .title

### CSS Selector Örnekleri

div → tüm div’ler

.product-card → product-card classına sahip element

#p-123 → id’si p-123 olan element

div.product-card > a.pr-link > h3.title → belirli bir path

# 6. Inspect Element ile Pratik (Browser Görevi)

Chrome’da bir haber sitesi aç (hurriyet.com.tr).

Bir başlığın üstüne sağ tık → Inspect.

Inspect panelinde HTML vurgulanacak.

Görev:

Aşağıdaki bilgileri çıkart:

Başlık tag’i (h1, h2 vb.)

Class/id bilgisi

Parent element

CSS selector

Görselin src değeri

# 7. Uygulamalı Görev (10 Element Bul)

Bir haber sitesini veya Kitapsec’i aç.
Inspect kullanarak 10 element bul ve şunları not et:

Tag adı

Class/id

Sayfadaki işlevi

Örnek:

h1.main-title — haber başlığı

p.summary — haber özeti

img.thumb — küçük görsel

a.category-link — kategori

span.price — fiyat

div.product-card — ürün kutusu

ul.menu > li — menü

table.stock — stok tablosu

form#search — arama formu

meta[name="description"] — SEO açıklaması

# 8. Sık Yapılan Hatalar

Görselde var ama HTML’de yok:
→ JavaScript ile yükleniyordur. (Gün 10–12’de çözülecek)

ID’ler her sayfada değişebilir:
→ Dinamik ID’lere güvenme.

Copy selector aşırı uzun olabilir:
→ Kırılgan olur. Kendi selector’unu yazmayı öğren.

Aynı class birçok elementte olabilir:
→ Parent-child ilişkisini doğru kurmalısın.

# 9. Mini Quiz (Cevaplamak Serbest)

<div> blok mu inline mı?

Bir linkin URL’si hangi attribute’da?

Class ile id arasındaki temel fark?

Copy selector neden her zaman güvenilir değildir?

# 10. Bugünün Uygulaması (Hemen Yapman Gereken)
✔ Görev 1

Haber sitesinde bir haber aç → Inspect.
Aşağıdakileri bul:

Başlık (tag + selector)

İlk paragraf

Bir görselin src’si

Bir kategori linkinin href’i

✔ Görev 2

Kitapsec.com’da tek bir ürün kartı incele:

Ürün adı (selector)

Fiyat (selector)

Ürün linki (href)

✔ Görev 3

Yukarıdaki örnek HTML’in DOM ağacını elle çiz.
