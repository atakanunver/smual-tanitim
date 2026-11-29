# Dijital Okul — Tanıtım Sayfası

Şehit Murat Ustaoğlu Anadolu Lisesi'nin dijital okul portalı [smual.app](https://smual.app) için hazırlanmış tek sayfalık tanıtım sitesi.

> Promotional single-page site for the digital school portal of Şehit Murat Ustaoğlu Anadolu Lisesi (Turkey).

## Ne içerir

- Portalın rollerine göre (öğretmen, öğrenci, veli, yönetici) kısa tanıtım
- Portal ekran görüntüleri, örnek (sahte) verili bir deneme kopyasından alınmıştır
- Duyuru, ödev, sınav, devamsızlık ve program gibi modüllerin özeti

## Kullanım

Site statik HTML ve görsellerden oluşur. Derleme gerekmez:

```bash
git clone https://github.com/atakanunver/smual-tanitim.git
cd smual-tanitim
python3 -m http.server 8080
```

Tarayıcıda `http://localhost:8080` adresini açın. Sayfa GitHub Pages üzerinden de yayınlanabilir.

## Yapı

| Dosya | Açıklama |
|---|---|
| `index.html` | Tanıtım sayfası |
| `img/` | Portal ekran görüntüleri (sahte veri) |

## Lisans

Lisans belirlenmedi. Tüm hakları saklıdır.

## Geliştirici ve okul

Şehit Murat Ustaoğlu Anadolu Lisesi, Bilişim Teknolojileri Öğretmenliği.
