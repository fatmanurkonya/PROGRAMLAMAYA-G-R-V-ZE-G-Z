# Kalbur Saman

Programlamaya Giriş dersi vize projesi için hazırlanan masal derlemesi web sayfası.

## Öğrenci Bilgileri

- Ad Soyad: Fatmanur Konya
- Öğrenci Numarası: 86250017
- Üniversite: İstanbul Medipol Üniversitesi
- Bölüm: Görsel İletişim Tasarımı
- Sınıf: 2. sınıf
- Ders: Programlamaya Giriş

## Projenin Amacı

Sekiz masalın kısa uyarlamasını, kullanıcıların kolayca bulabileceği ve okuyabileceği bir web sayfasında bir araya getirmek.

## Özellikler

- Sekiz masal kartı
- Masal adına göre arama
- Kategoriye göre filtreleme
- Masalları okuma penceresinde açma
- Okuma yazısını büyütme ve küçültme
- Telefon ekranına uyum sağlayan tasarım
- Pastel pembe, açık mavi ve lila renkler

## Kullanılan Teknolojiler

HTML, içsel CSS ve içsel JavaScript kullanılmıştır. Stil ve JavaScript kodları tek HTML dosyasının içinde bulunmaktadır.

## Nasıl Açılır?

1. Depodaki `online_viewer_net-7.html` dosyasını indirin.
2. İndirilen dosyayı bir web tarayıcısıyla açın.
3. Arama veya kategori seçimiyle bir masal bulun.
4. “Masal oku” düğmesine basarak metni açın.

## Masal Listesi

1. Keloğlan ve Sihirli Taş
2. Keloğlan ve Dev
3. Sabır Taşı
4. Altın Bülbül
5. Sihirli Sofra
6. İnatçı Keçi
7. Kurnaz Tilki
8. Açıl Sofram Açıl

## Yapay Zekâ Kullanımı

Kodun hazırlanması, kısa masal uyarlamaları ve düzenlemeler için ChatGPT desteği alınmıştır. Kullanım ayrıntıları proje raporunda açıklanmaktadır.

## Görsel Kaynağı

Kapak görseli: Andrea Stöckel / Public Domain Pictures.

## Proje Raporu

Rapor PDF’i, LaTeX kaynak dosyası ve raporda kullanılan ekran görüntüleri depoya eklenecektir.

## Sunum Videosu

https://youtu.be/banDF5_eRGo
## Proje Güncellemesi

Kalbur Saman projesinin tek HTML dosyasında yer alan CSS ve JavaScript kodları CodePen’de ayrı panellere taşındı. Proje ZIP olarak dışa aktarıldı. Tarayıcıda çalıştırılabilen sürüm `untitled-3/dist` klasöründe yer alıyor.

## Proje Dosyaları

- [`index.html`](untitled-3/dist/index.html) — Sayfanın yapısını ve içeriğini oluşturur.
- [`style.css`](untitled-3/dist/style.css) — Renkleri, yazı tiplerini ve sayfa düzenini belirler.
- [`script.js`](untitled-3/dist/script.js) — Masal kartlarını listeler, arama ve kategori filtrelerini çalıştırır ve seçilen masalı okuma penceresinde açar.

## Projeyi Çalıştırma

GitHub’da **Code → Download ZIP** seçeneğiyle projeyi indirin. ZIP’i açtıktan sonra `untitled-3/dist/index.html` dosyasını tarayıcıda açın. Kapak görselinin yüklenmesi için internet bağlantısı gerekir.
## Final Projesi — Kalbur Saman

Vize projesinde hazırladığım Türk masalları sitesini, Google Colab’da
metin analizi ve API entegrasyonu ekleyerek geliştirdim. Final
dosyaları `FINAL DISK` klasöründe bulunmaktadır.

### Eklenen Özellikler

- Sekiz masalın kelime sayıları ve anahtar kelimeleri.
- Kelime sıklığı grafiği ve kelime bulutu.
- Masal uzunluklarının karşılaştırılması.
- Kelime kullanımına göre masal benzerliği grafiği.
- Türkçe Vikipedi’den Keloğlan, Masal ve Dev hakkında bilgi getiren özellik.

### Google Colab Analizi

Sitedeki sekiz masalın metinlerini Python ile analiz ettim.
Metinleri küçük harfe dönüştürüp noktalama işaretlerini ve
belirlenen durak kelimeleri temizledim.

Pandas ile verileri düzenledim, NLTK ile Türkçe durak kelimeleri
kullandım. Grafikler için Matplotlib ve Seaborn, kelime bulutu
için WordCloud kullandım. Anahtar kelimeleri scikit-learn
kütüphanesindeki TF-IDF yöntemiyle çıkardım. Masalları kosinüs
benzerliğiyle karşılaştırdım.

Analizlerin ve görselleştirmelerin tamamı Google Colab’da
gerçekleştirildi. Grafikler daha sonra web sitesine aktarıldı.
Notebook dosyası `Kalbur_Saman_Metin_Analizi.ipynb` adıyla
`FINAL DISK` klasöründe yer almaktadır.

### Analiz Sonuçları

- Sekiz masal toplam 834 kelimeden oluşmaktadır.
- Temizlik sonrasında 461 farklı kelime biçimi bulunmuştur.
- En sık kullanılan kelime 9 tekrar ile “keloğlan” olmuştur.
- En uzun masal 114 kelimeyle Keloğlan ve Sihirli Taş,
  en kısa masal 94 kelimeyle İnatçı Keçi olmuştur.
- Kelime kullanımına göre en benzer çift, yaklaşık 0,185
  kosinüs benzerliğiyle iki Keloğlan masalıdır.

Türkçe kök bulma uygulanmadığından çekimli kelimeler ayrı
sayılmıştır. Benzerlik puanları ortak kelime kullanımını ölçer.

### API Entegrasyonu

Türkçe Vikipedi’nin MediaWiki Action API’sini kullandım.
Bu API’yi, okuyucuların masallardaki karakterler ve masal türü
hakkında Türkçe ek bilgi edinebilmesi için tercih ettim.

Kullanıcı bir konu seçip “Bilgi getir” düğmesine bastığında
JavaScript ile API’ye istek gönderilir. Dönen JSON verisindeki
başlık ve giriş metni işlenerek sayfada gösterilir. Sonuçta
Vikipedi kaynak bağlantısı da sunulur.

Veri yüklenirken durum mesajı gösterilir. Bağlantı sorunu,
zaman aşımı ve içerik bulunamaması durumları için mesajlar
hazırlanmıştır.

### Tasarım Bütünlüğü

Analiz ve bilgi keşfi bölümlerinde sitenin pastel pembe, mavi
ve mor renklerini kullandım. Analiz sonuçları, okuyucuların
masalları karşılaştırmasına yardımcı olur. API özelliği ise
okudukları içerikle ilgili yeni bilgiler keşfetmelerini sağlar.

### Projeyi Çalıştırma

1. Depoyu “Code → Download ZIP” seçeneğiyle indirin.
2. ZIP dosyasını açın.
3. `FINAL DISK` klasöründeki `index.html` dosyasını tarayıcıda açın.
4. `style.css` ve `script.js` dosyaları aynı klasörde bulunmalıdır.

API’den bilgi alınması ve kapak görselinin yüklenmesi için
internet bağlantısı gereklidir.
## Final Projesi Video Sunumu

https://youtu.be/RgCod5k-h3o
