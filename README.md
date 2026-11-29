# smual.app — Dijital Okul

Şehit Murat Ustaoğlu Anadolu Lisesi Dijital Okul Portalı Tanıtım Sayfası

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/PWA-Mobile--First-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA">
  <img src="https://img.shields.io/badge/Live-smual.app-009688?style=flat-square&logo=cloudflare&logoColor=white" alt="smual.app">
  <img src="https://img.shields.io/badge/License-AGPL%20v3-blue?style=flat-square" alt="License: AGPL v3">
</p>

<p align="center">
  <img src="img/ogrenci_ana.webp" width="750" alt="smual.app Dijital Okul Portalı Öğrenci Arayüzü" />
</p>

Şehit Murat Ustaoğlu Anadolu Lisesi'nin dijital okul ekosistemi olan [smual.app](https://smual.app) için hazırlanmış açık kaynaklı vitrin ve tanıtım sitesidir. Öğrencilerin, velilerin, öğretmenlerin ve yöneticilerin kullandığı modülleri, ekran görüntülerini ve mimariyi özetler.

> **smual.app Showcase:** Modern, mobile-first presentation site for the digital school portal of Şehit Murat Ustaoğlu Anadolu Lisesi (Turkey). Connects four core roles (student, parent, teacher, manager) with real-time academic tracking, gamified learning, and administrative tools.

---

## Öne Çıkan Modüller ve Roller

- 🎓 **Öğrenci Portalı:** Günlük ders programı, ödevler, sınav takvimi, devamsızlık durumu; Soru Maratonu ve Bilgi Arenası ile oyunlaştırılmış öğrenme, Sudoku ve zekâ oyunları.
- 👨‍👩‍👧 **Veli Portalı:** Öğrencinin anlık devamsızlık durumu, ders notları, okul duyuruları, gezi ve etkinlik izin onayları.
- 👩‍🏫 **Öğretmen Paneli:** Sınıf bazlı ödev atama, sınav sonuç ve kazanım analizi, kütüphane barkodlu kitap ödünç/iade yönetimi.
- 🏛️ **Yönetici Paneli:** Okul genel devamsızlık oranları, SMS bildirim durumları, ders programı eşitlemesi ve acil okul duyuruları.
- 📱 **Mobil Öncelikli PWA:** Hem masaüstü hem de mobil cihazlarda (360px–1440px) kusursuz çalışan, ana ekrana eklenebilen Progressive Web App deneyimi.
- 🔒 **Güvenli Veri & Sentetik Tanıtım:** Tanıtım sayfasındaki tüm ekran görüntüleri ve veriler sentetiktir; gerçek öğrenci, veli veya öğretmen verisi içermez.

---

## Portal Mimarisi ve Veri Akışı

```mermaid
flowchart TD
  subgraph KULLANICILAR["Kullanıcı Cihazları (PWA / Web)"]
    Ogrenci["Öğrenciler (Mobil PWA)"]
    Veli["Veliler (Mobil PWA)"]
    Ogretmen["Öğretmenler (Masaüstü / Tablet)"]
    Yonetici["Okul Yönetimi (Yönetim Paneli)"]
  end

  subgraph ERISIM["Güvenli Dış Erişim Katmanı"]
    CFTunnel["Cloudflare Tunnel (smual.app)<br/>SSL/TLS Sonlandırma · DDOS Koruması"]
  end

  subgraph SUNUCU["Merkezi Dijital Okul Servisi (Farabi)"]
    FastAPIApp["farabi-okul (:9090)<br/>FastAPI · Jinja2 · Vanilla JS"]
    AuthModule["Rol Tabanlı Kimlik Denetimi<br/>(Oturum & CSRF Doğrulama)"]
    FastAPIApp --> AuthModule
  end

  subgraph VERI["Veri Katmanı"]
    PG[("PostgreSQL (okul_ana)<br/>Kullanıcılar · Dersler · Sorular")]
    SQLite[("SQLite (okul.db, WAL Modu)<br/>Oturumlar · Hızlı Önbellek")]
  end

  subgraph ENTEGRASYON["Entegre Okul Servisleri"]
    SMS["farabi-smssistemi (:8020)<br/>Devamsızlık & Veli Bildirimi"]
    Pano["farabi-yoklama-dashboard (:80)<br/>Tahta Yoklama Eşitleme"]
  end

  Ogrenci -->|HTTPS| CFTunnel
  Veli -->|HTTPS| CFTunnel
  Ogretmen -->|HTTPS| CFTunnel
  Yonetici -->|HTTPS| CFTunnel

  CFTunnel --> FastAPIApp
  FastAPIApp --> PG
  FastAPIApp --> SQLite
  FastAPIApp -->|İzin ve Yoklama Senkronizasyonu| Pano
  FastAPIApp -->|Otomasyon Tetikleme| SMS
```

---

## Ekran Görüntüleri Galerisi

| Öğrenci Ana Ekranı | Öğretmen Yönetim Paneli |
|:---:|:---:|
| <img src="img/ogrenci_ana.webp" width="450" alt="Öğrenci Ana Ekranı" /> | <img src="img/ogretmen_ana.webp" width="450" alt="Öğretmen Paneli" /> |
| **Veli Bilgilendirme Ekranı** | **Yönetici İdari Özeti** |
| <img src="img/veli_ana.webp" width="450" alt="Veli Ekranı" /> | <img src="img/yonetici_ana.webp" width="450" alt="Yönetici Paneli" /> |
| **Soru Maratonu (Oyunlaştırılmış Öğrenme)** | **Bilgi Arenası** |
| <img src="img/maraton.webp" width="450" alt="Soru Maratonu" /> | <img src="img/arena.webp" width="450" alt="Bilgi Arenası" /> |
| **Not ve Akademik Analitik** | **Zekâ Oyunları ve Sudoku** |
| <img src="img/analitik.webp" width="450" alt="Not ve Analitik" /> | <img src="img/sudoku.webp" width="450" alt="Sudoku ve Zeka Oyunları" /> |

---

## Kurulum ve Yerel Kullanım

Tanıtım sitesi saf HTML, CSS ve hafif JavaScript'ten oluşur; derleme adımı gerektirmez:

```bash
# Depoyu klonlayın
git clone https://github.com/atakanunver/smual-tanitim.git
cd smual-tanitim

# Basit bir HTTP sunucusu başlatın
python3 -m http.server 8080
```

Tarayıcınızda `http://localhost:8080` adresini açarak siteyi inceleyebilirsiniz. Site GitHub Pages üzerinden de doğrudan yayınlanabilir.

---

## Dosya Yapısı

```text
smual-tanitim/
├── index.html       # Tanıtım ana sayfası (cam tema, duyarlı yerleşim)
├── img/             # Sentetik portal ekran görüntüleri (WebP)
│   ├── ogrenci_ana.webp
│   ├── ogretmen_ana.webp
│   ├── veli_ana.webp
│   ├── yonetici_ana.webp
│   ├── maraton.webp
│   ├── arena.webp
│   ├── analitik.webp
│   ├── odevler.webp
│   └── sudoku.webp
├── LICENSE          # GNU AGPL v3 lisansı
└── README.md        # Mimari şemalı proje dokümantasyonu
```

---

## Lisans

Bu proje **GNU Affero General Public License v3.0 (AGPL-3.0)** ile lisanslanmıştır. Detaylar için [`LICENSE`](LICENSE) dosyasını inceleyebilirsiniz.

---

## Geliştirici ve Okul

**Şehit Murat Ustaoğlu Anadolu Lisesi** — Kurşunlu / Çankırı  
Bilişim Teknolojileri Öğretmenliği · Geliştirici: **Atakan Ünver**  
Canlı Portal: [smual.app](https://smual.app)
