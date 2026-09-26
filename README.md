# Bükülen Uzay-Zaman

Dünya'nın kütlesinin çevresindeki uzay-zamanı nasıl büktüğünü gösteren, tarayıcıda çalışan 3 boyutlu bir simülasyon (Three.js + WebGL).

`index.html` dosyasını bir tarayıcıda açman yeterli; kurulum gerekmez (Three.js CDN'den yüklenir).

## Neler var?

- **3B hacim**: Uzayı dolduran bir ızgara kafes. Her nokta, Dünya'nın merkezine doğru *her yönden* çekilir; çizgiler Dünya'ya yaklaştıkça sıkışır ve bükülür.
- **2B levha**: Alışık olduğumuz "lastik çarşaf" gösterimi. Aslında 3B resmin tek bir dilimidir.
- **İkisi**: İki gösterimi üst üste koyarak farkı görmeni sağlar.
- **Yerçekiminin oluşumu**: Kütle belirdiğinde bükülme anında değil, ışık hızında dışa yayılan bir dalga (kütleçekim dalgası) olarak ızgaraya yayılır. Kütle kaydırıcısıyla oynadığında da aynı dalga oluşur.
- **Uydu fırlat / Işık gönder**: Test cisimleri bükülmüş uzayda serbestçe hareket eder. Uydular yörüngeye girer veya düşer; ışık ışınları Dünya'nın yanından geçerken sapar (genel görelilikteki 2 kat sapma dahil).
- **Renk**: Zamanın akış hızını gösterir. Turuncu bölgelerde saatler uzak uzaya göre daha yavaş işler.
- **Ay**: Kendi küçük bükülmesiyle Dünya'nın çevresinde döner.

Ölçekler temsilidir; gerçek bükülme görünür olsun diye milyarlarca kat abartılmıştır. Panel değerleri (yüzey yerçekimi, kaçış hızı, yüzeyde yılda ~22 ms saat gecikmesi) gerçek Dünya değerlerinin kütleyle ölçeklenmiş hâlidir.

## Kontroller

- Sürükle: döndür · Tekerlek / iki parmak: yakınlaştır · Sağ tık sürükle: kaydır
