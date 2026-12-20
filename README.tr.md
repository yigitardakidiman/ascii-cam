# ASCIIcam - Kameranızı ASCII Sanatına Dönüştürün

[English](README.md) · **Türkçe**

Canlı kamera akışınızı ASCII karakterlerine dönüştüren interaktif bir web uygulaması.

## 🚀 Başlamak

1. `index.html` dosyasını bir web tarayıcısında açın
2. Kamera erişim izni verin
3. Hazır! Canlı ASCII video akışını göreceksiniz

## 🎮 Kontroller

### Panel Kontrolleri
- **Parlaklık**: Video parlaklığını ayarlayın (-50 ~ +50, varsayılan: -30)
- **Metin Rengi**: ASCII karakterlerinin rengini seçin (varsayılan: yeşil #00ff00)
- **Arka Plan**: Arka plan rengini değiştirin (varsayılan: siyah #000000)
- **Dışa Aktar**: O anki ASCII karesini .txt, .jpg veya .png olarak kaydedin
- **Fotoğraf**: O anki kareyi 2 saniye dondurur, sonra canlı akışa döner

### Klavye Kısayolları
- **SPACE** - Fotoğraf çek
- **S** - .txt olarak kaydet
- **R** - Parlaklığı 0'a sıfırla

## ✨ Özellikler

✅ **Canlı Kamera Akışı** - Gerçek zamanlı ASCII dönüşümü
✅ **Ayna Efekti** - Kamera görüntüsü yatay çevrilir
✅ **Ayarlanabilir Parlaklık** - Video karşıtlığını optimize et
✅ **Özelleştirilebilir Renkler** - Metin ve arka plan renkleri (varsayılan: yeşil yazı, siyah arka plan)
✅ **Fotoğraf Çekme** - Tek bir kareyi dondur
✅ **Çoklu Format Dışa Aktarma** - TXT, JPG, PNG formatlarında kaydet
✅ **Otomatik Çözünürlük** - Karakter sayısı pencere boyutuna göre ayarlanır
✅ **Responsive Tasarım** - Tüm cihazlarda çalışır

## 📋 Sistem Gereksinimleri

- Modern web tarayıcı (Chrome, Firefox, Safari, Edge)
- Çalışan webcam/kamera
- HTTPS bağlantısı (veya localhost)

## 🔒 Gizlilik

- Tüm işlemler tarayıcınızda gerçekleşir
- Hiçbir veri sunucuya gönderilmez
- Kameranızı yalnızca siz kontrol edersiniz

## 💡 İpuçları

1. **En iyi sonuçlar için**: İyi aydınlatılmış bir ortamda kullanın
2. **Daha fazla detay**: Pencereyi büyütün, karakter ızgarası da onunla büyür
3. **Parlaklığı deneyin**: Gölgeli alanlar için parlaklığı artırın
4. **Kare kaydetmek**: SPACE ile kareyi dondurun, sonra görsel olarak dışa aktarın

## 🛠️ Geliştirici Notları

- **ASCII karakterler**: ` .,;:=|!/+*#%@` ve ardından `a–z`, `A–Z`; açıktan koyuya sıralı (`ascii.js` içindeki `ASCII_CHARS`)
- **Varsayılan parlaklık**: -30 (daha koyu görünüm)
- **Varsayılan metin rengi**: Yeşil (#00ff00)
- **Varsayılan arka plan**: Siyah (#000000)
- **Ayna efekti**: Canvas'ın yatay çevrilmesi ile sağlanır
- **Karakter ızgarası**: Açılışta ve pencere yeniden boyutlandırıldığında kapsayıcı boyutuna göre yeniden hesaplanır
- **Responsive tasarım**: Flex layout kullanılmıştır
- **En boy oranı**: Kamera görüntüsünün oranı korunur
- **Tüm modern tarayıcılarla uyumludur**

---

Eğlenceli ASCII'lemeler! 🎨
