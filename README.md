# SocialBoost - Sosyal Medya Ajansı Web Sitesi

Modern, minimal ve SEO uyumlu sosyal medya ajansı tanıtım web sitesi.

## 🚀 Özellikler

- **SEO Optimizasyonu**: Tam meta etiketleri, Open Graph ve yapılandırılmış veri (Schema.org)
- **Responsive Tasarım**: Mobil, tablet ve masaüstü cihazlarda mükemmel görünüm
- **Modern UI/UX**: Temiz, minimal ve kullanıcı dostu arayüz
- **Performans**: Hızlı yükleme ve optimize edilmiş kod
- **Erişilebilirlik**: Semantik HTML ve ARIA etiketleri

## 📁 Dosya Yapısı

```
/
├── index.html      # Ana sayfa (SEO optimizasyonlu)
├── styles.css      # Modern CSS stilleri (responsive)
├── script.js       # JavaScript animasyonları ve etkileşimler
├── robots.txt      # Arama motoru robotları için yönlendirme
├── sitemap.xml     # SEO için site haritası
└── README.md       # Proje dokümantasyonu
```

## 🎨 Tasarım Özellikleri

### Renkler
- **Birincil Renk**: #6366f1 (İndigo)
- **İkincil Renk**: #8b5cf6 (Mor)
- **Koyu Renk**: #1e293b
- **Açık Renk**: #f8fafc

### Bölümler
1. **Hero Section**: Çarpıcı başlık ve istatistikler
2. **Hizmetler**: 6 farklı hizmet kartı
3. **Hakkımızda**: Ajans bilgileri ve özellikler
4. **İletişim**: İletişim bilgileri ve form

## 🔍 SEO Özellikleri

- Semantik HTML5 etiketleri
- Meta açıklamaları ve anahtar kelimeler
- Open Graph (Facebook) etiketleri
- Twitter Card etiketleri
- Schema.org yapılandırılmış verisi
- Canonical URL
- robots.txt ve sitemap.xml
- Responsive ve mobil uyumlu
- Hızlı yükleme süresi

## 🚀 Kullanım

Web sitesini görüntülemek için `index.html` dosyasını bir web tarayıcısında açın:

```bash
# Basit HTTP sunucusu ile (Python 3)
python -m http.server 8000

# Veya
open index.html
```

Tarayıcınızda `http://localhost:8000` adresine gidin.

## 📝 Özelleştirme

### İletişim Bilgilerini Değiştirme
`index.html` dosyasındaki iletişim bölümünde:
- E-posta: `info@socialboost.com`
- Telefon: `+90 555 123 45 67`
- Adres: İstanbul, Türkiye

### Renkleri Değiştirme
`styles.css` dosyasındaki `:root` değişkenlerini düzenleyin:
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    /* ... diğer renkler */
}
```

### İçerikleri Güncelleme
Tüm metinler `index.html` içinde düzenlenebilir. Hizmetler, hakkımızda ve diğer bölümlerin içeriğini ihtiyacınıza göre değiştirin.

## 📱 Responsive Breakpoint'ler

- **Mobil**: < 480px
- **Tablet**: < 768px
- **Masaüstü**: > 768px

## 🌐 Tarayıcı Desteği

- Chrome (son 2 versiyon)
- Firefox (son 2 versiyon)
- Safari (son 2 versiyon)
- Edge (son 2 versiyon)

## 📄 Lisans

Bu proje özgürce kullanılabilir.

## 🤝 Katkıda Bulunma

Projeye katkıda bulunmak isterseniz, pull request gönderebilirsiniz.

---

**Not**: Gerçek bir projede kullanmadan önce:
- Domain adını güncelleyin
- Gerçek iletişim bilgilerini ekleyin
- Analytics kodunu ekleyin (Google Analytics, etc.)
- Form backend'ini bağlayın
- Gerçek görselleri ekleyin
- SSL sertifikası yükleyin