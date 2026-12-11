# Limonlu Avlu – Kafe & Restoran Tanıtım Sitesi

Bir kafe-restoran için hazırlanmış, mobil uyumlu tanıtım sitesi demosu. Küçük işletmelerin ihtiyaç duyduğu temel özellikleri tek sayfada bir araya getirir: menü, rezervasyon, iletişim ve konum.

> Bu bir portföy çalışmasıdır. İşletme adı, fiyatlar ve iletişim bilgileri örnektir.

**Canlı demo:** https://limonlu-avlu.vercel.app

![Limonlu Avlu ekran görüntüsü](screenshot.png)

## Özellikler

- **Kategorili menü:** Kahvaltı, ana yemek, tatlı ve içecek sekmeleri; klavyeyle de gezilebilir
- **Rezervasyon formu:** Tarih, saat ve kişi seçimi; geçmiş tarih ve geçmiş saatler otomatik engellenir, telefon numarası doğrulanır
- **WhatsApp entegrasyonu:** Rezervasyon bilgileri hazır mesaj olarak WhatsApp'a aktarılır; sabit WhatsApp butonu
- **Çalışma saatleri:** O günün satırı otomatik vurgulanır
- **Konum bölümü:** Harita görseli ve yol tarifi bağlantısı
- **Mobil uyumlu:** Telefon, tablet ve masaüstünde düzgün görünür
- **Koyu tema desteği:** Cihazın tema ayarına göre otomatik uyum
- **Erişilebilirlik:** Klavye odak göstergeleri, ekran okuyucu etiketleri, hareket azaltma tercihi desteği

## Kullanılan teknolojiler

- HTML5
- CSS3 (Grid, Flexbox, `light-dark()` ile tema)
- Vanilla JavaScript
- SVG illüstrasyonlar (harici görsel dosyası yok)

Harici kütüphane kullanılmadı; site tek bir `index.html` dosyasından oluşur ve hızlı açılır.

## Kendi işletmenize uyarlama

1. `index.html` içindeki `PHONE` değişkenine kendi WhatsApp numaranızı yazın (ör. `905xxxxxxxxx`)
2. `MENU` listesindeki ürünleri ve fiyatları güncelleyin
3. Adres, telefon ve çalışma saatlerini değiştirin
4. "Yol tarifi al" bağlantısına işletmenizin Google Haritalar linkini koyun

## İletişim

Benzer bir siteye ihtiyacınız varsa bana Bionluk üzerinden ulaşabilirsiniz.
