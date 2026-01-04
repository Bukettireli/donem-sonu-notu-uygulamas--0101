# 📚 Üniversite Not Hesaplama Sistemi

Üniversite öğrencilerinin vize ve final notlarına göre dönem sonu notunu hesaplayan ve harf notu belirleyen basit bir JavaScript uygulaması.

## 🎯 Özellikler

- ✅ Vize ve final notlarını kullanarak dönem notu hesaplama
- ✅ Otomatik harf notu belirleme (A-F arası)
- ✅ Geçme/kalma durumu kontrolü
- ✅ Responsive tasarım
- ✅ Kullanıcı dostu arayüz

## 📊 Not Sistemi

| Harf Notu | Puan Aralığı |
|-----------|--------------|
| A         | 90 - 100     |
| B         | 80 - 89      |
| C         | 70 - 79      |
| D         | 60 - 69      |
| E         | 50 - 59      |
| F         | 0 - 49       |

## 🧮 Hesaplama Formülü
```
Dönem Notu = (Vize × 0.30) + (Final × 0.70)
```

- **Vize:** %30 ağırlık
- **Final:** %70 ağırlık

## 🚀 Kurulum

1. Projeyi klonlayın:
```bash
git clone https://github.com/KULLANICI_ADINIZ/donem-sonu-notu-uygulaması-0101.git
```

2. Proje klasörüne gidin:
```bash
cd donem-sonu-notu-uygulaması-0101
```

3. `index.html` dosyasını tarayıcınızda açın

## 💻 Kullanım

1. Tarayıcınızda `index.html` dosyasını açın
2. Konsolunuzu açın (F12 veya sağ tık > İncele > Console)
3. Otomatik olarak hesaplanan notları görün

### Notları Değiştirme

`script.js` dosyasındaki vize ve final değerlerini değiştirin:
```javascript
const vize = 53;   
const final = 82;  
```

## 📁 Proje Yapısı
```
donem-sonu-notu-uygulaması-0101/
├── index.html      # Ana HTML dosyası
├── script.js       # JavaScript kodu
├── style.css       # Stil dosyası
└── README.md       # Proje dokümantasyonu
```

## 📝 Örnek Çıktı
```
=== NOT HESAPLAMA SİSTEMİ ===
Vize Notu: 53
Final Notu: 82
Dönem Notu: 73.30
Harf Notu: C
Durum: Geçti ✅
============================
```

## 👨‍💻 Geliştirici

**İsminiz**
- GitHub: [@kullanici-adiniz](https://github.com/kullanici-adiniz)

## 🌟 Teşekkürler

Bu projeyi beğendiyseniz ⭐ vermeyi unutmayın!
```

**Not:** Bu proje eğitim amaçlı geliştirilmiştir.

---

## Adım 4: Proje Yapısını Kontrol Et

Sol taraftaki **Explorer** panelinde şunu göreceksiniz:
```
📁 donem-sonu-notu-uygulaması-0101
  📄 index.html
  📄 script.js
  📄 style.css
  📄 README.md
```

---

## Adım 5: Test Et

Projeyi test etmek için:

1. **index.html** dosyasına sağ tıklayın
2. **Open with Live Server** seçin (Live Server extension yüklüyse)

VEYA

1. **index.html** dosyasını tarayıcıya sürükle-bırak yapın
2. **F12** ile konsolu açın
3. Notları görün!

### **6. LICENSE (MIT)**
```
MIT License

Copyright (c) 2025 İsminiz

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

