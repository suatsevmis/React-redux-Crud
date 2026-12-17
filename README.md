# React & Redux Toolkit Ürün Yönetim Uygulaması

Bu proje; modern web geliştirme pratikleri kullanılarak *React* ve *Redux Toolkit* ile geliştirilmiş, kapsamlı bir *Ürün Yönetim (CRUD)* uygulamasıdır. Uygulama, merkezi durum yönetiminin (Global State Management) gerçek bir senaryoda nasıl kurgulanacağını göstermek amacıyla tasarlanmıştır. Kullanıcılar arayüz üzerinden yeni ürünler ekleyebilir, mevcut ürünleri güncelleyebilir, silebilir, isimlerine göre anlık arama yapabilir ve fiyatlarına göre sıralayabilirler.

---

## 🎯 Projenin Amacı ve Öğrenim Çıktıları

Bu proje geliştirilirken aşağıdaki temel yazılım mimarisi ve frontend kavramlarına odaklanılmıştır:

* *Merkezi State Yönetimi:* Bileşenler arası karmaşık veri aktarımları (prop drilling) yerine *Redux Toolkit* kullanarak tek bir merkezden (store) veri yönetimi.
* *Modüler Bileşen Mimarisi:* Tekrar kullanılabilir (reusable) UI bileşenleri (Input, Button, Modal, ProductCard) oluşturarak temiz ve sürdürülebilir kod yazımı.
* *Dinamik Veri Manipülasyonu:* Mevcut veri dizisini bozmadan anlık arama (filter) ve fiyata göre artan/azalan sıralama (sort) işlemlerinin uygulanması.

---

## 🚀 Detaylı Özellikler

* *Ürün Ekleme (Create):* Sağ üst köşedeki ekleme butonuna tıklandığında açılan dinamik modal penceresi üzerinden ürün adı, fiyatı ve görseli girilerek listeye yeni ürün eklenir.
* *Ürün Listeleme (Read):* Eklenen tüm ürünler, kullanıcı dostu ve duyarlı (responsive) kart tasarımları halinde ana ekranda listelenir.
* *Ürün Güncelleme (Update):* Ürün kartlarının sağ üst köşesindeki seçenekler menüsü aracılığıyla ilgili ürünün mevcut bilgileri modal içerisine aktarılır ve düzenlenerek kaydedilir.
* *Ürün Silme (Delete):* İstenmeyen ürünler tek tıkla Redux state'inden ve arayüzden kalıcı olarak kaldırılır.
* *Anlık Arama (Search):* Üst menüde yer alan arama çubuğuna yazılan her karakterle birlikte ürün listesi büyük/küçük harf duyarsız (toLowerCase) olarak anlık filtrelenir.
* *Fiyata Göre Sıralama (Sort):* Açılır menü (dropdown) üzerinden ürünler fiyata göre *Artan (ASC)* veya *Azalan (DESC)* şekilde yeniden sıralanır.

---

## 🛠️ Kullanılan Teknolojiler

* *[React](https://react.dev):* Bileşen tabanlı kullanıcı arayüzü geliştirme kütüphanesi.
* *[Redux Toolkit](https://js.org) & [React-Redux](https://js.org):* Uygulama genelindeki veri ve modal durumlarını öngörülebilir şekilde yönetmek için kullanıldı.
* *[Tailwind CSS](https://tailwindcss.com):* Hızlı, modern ve esnek arayüz stillendirmeleri için utility-first CSS çatısı olarak tercih edildi.
* *[React Icons](https://github.io):* Arayüzdeki ekleme, menü ve işlem ikonları için kullanıldı.
* *[Vite](https://vitejs.dev):* Hızlı geliştirme sunucusu ve optimize edilmiş derleme (build) aracı.

---

## 🧠 Redux Mimarisi ve Veri Akışı

Uygulamanın kalbi src/redux klasörü altında yer alan iki ana dilimden (slice) oluşur:

1. *store.js:* Uygulamadaki tüm reducer'ların birleştirildiği ve App bileşenine Provider aracılığıyla sunulduğu ana depo dosyasıdır.
2. *dataSlice.js:* Ürün listesini (data) ve arama kelimesini (keyword) tutar. İçerisindeki temel aksiyonlar:
   * createDataFunc: Yeni ürünü mevcut diziye ekler.
   * deleteDataFunc: Seçilen ürünün id değerine göre filtreleme yaparak ürünü siler.
   * updateDataFunc: Düzenlenen ürünün bilgilerini mevcut dizideki ilgili öğeyle değiştirir.
   * sortingDataFunc: Ürünleri fiyat değerine göre artan veya azalan olarak sıralar.
   * searchDataFunc: Arama kutusuna girilen metni keyword state'ine kaydeder.
3. *modalSlice.js:* Ekleme ve güncelleme işlemlerinde kullanılan açılır pencerenin (Modal) görünürlük durumunu (true/false) modalFunc aksiyonu ile kontrol eder.

---

## 📁 Proje Klasör Yapısı

text
React-Reduxproject/
├── public/                 # Statik dosyalar
├── src/
│   ├── components/         # Tekrar kullanılabilir arayüz bileşenleri
│   │   ├── Button.jsx      # Özelleştirilebilir genel buton bileşeni
│   │   ├── Header.jsx      # Marka başlığı, sıralama, arama ve ekleme butonunu barındıran üst bar
│   │   ├── Input.jsx       # Formlarda kullanılan standart veri giriş bileşeni
│   │   ├── Modal.jsx       # Ürün ekleme ve güncelleme formlarını barındıran açılır pencere
│   │   └── ProductCard.jsx # Her bir ürünün görselini, adını, fiyatını ve işlem menüsünü gösteren kart
│   ├── pages/              # Uygulama sayfaları
│   │   ├── Product.jsx     # Redux'tan gelen verilerin arama ve sıralama süzgecinden geçirilip listelendiği ana ekran
│   │   └── Test.jsx        # Geliştirme ve bileşen testleri için ayrılmış sayfa
│   ├── redux/              # Global state yönetimi dosyaları
│   │   ├── dataSlice.js    # Ürün CRUD, arama ve sıralama mantığı
│   │   ├── modalSlice.js   # Modal açma/kapama kontrolü
│   │   └── store.js        # Redux Store yapılandırması
│   ├── App.jsx             # Sayfa düzeni ve genel bileşenlerin birleştiği kök bileşen
│   ├── index.css           # Tailwind CSS direktifleri ve global stiller
│   └── main.jsx            # React uygulamasının DOM'a bağlandığı giriş noktası
├── package.json            # Proje bağımlılıkları ve script'ler
└── vite.config.js          # Vite derleyici yapılandırması


---

