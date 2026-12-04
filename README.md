# İstanbul Airbnb İlanlarında Gecelik Fiyat Tahmini

BYM447 Makine Öğrenmesi dönem projesi – Yusuf Demirci (230609037)

İstanbul'daki Airbnb ilanlarının gecelik fiyatı, ilanın yayımlandığı anda bilinen özelliklerden (konum, oda tipi, kapasite, olanaklar, minimum konaklama, yorum geçmişi) tahmin edilir. Not defteri keşifsel analiz, ön işleme hattı, referans model + 5 yöntem, hiperparametre ayarı, ablasyon çalışması, öğrenme/doğrulama eğrileri, hata analizi ve iyileştirme denemelerini içerir.

## Sonuç (test kümesi)
| Model | RMSLE | R² (log) | Medyan % hata |
|---|---|---|---|
| Referans (medyan) | 0,837 | 0,000 | %46,3 |
| Ridge regresyon | 0,552 | 0,565 | %28,9 |
| **Histogram Gradyan Artırma (son model)** | **0,448** | **0,714** | **%18,3** |

Ev sahibine göre gruplu çapraz doğrulamada son modelin RMSLE'si 0,534'tür. Yani raporlanan başarı, platformda zaten ilanı olan ev sahipleri için geçerlidir (ayrıntı raporun 9. bölümünde).

## Veri
- Kaynak: [Inside Airbnb](https://insideairbnb.com/get-the-data/) – İstanbul, Marmara, Türkiye, **25 Eylül 2026** anlık görüntüsü, lisans CC BY 4.0
- Dosya: https://data.insideairbnb.com/turkey/marmara/istanbul/2026-09-25/data/listings.csv.gz
- Veri dosyası bu depoya eklenmemiştir. Not defteri, aynı klasörde `listings.csv.gz` varsa onu, yoksa yukarıdaki bağlantıyı okur. Inside Airbnb eski anlık görüntüleri zamanla kaldırabildiği için sonuçların birebir tekrarı aynı tarihli dosyayı gerektirir.

## Çalıştırma
```bash
pip install -r requirements.txt
# listings.csv.gz dosyasını bu klasöre koyun (isteğe bağlı)
jupyter nbconvert --to notebook --execute bym447_istanbul_airbnb.ipynb
```
Tüm rastgelelik `random_state = 42` ile sabitlenmiştir. Çalışma süresi 4 çekirdekli bir makinede yaklaşık 60 dakikadır. Tablolar `outputs/`, şekiller `figures/` klasörüne yazılır.

## Yapay zekâ kullanımı
Bu projede Claude (Anthropic) kullanılmıştır; ayrıntılı beyan raporun 11. bölümündedir.
