# 02 - Veri Temizleme ve Kalite Kontrolü

Bu klasör, Öğrenci 1'in hazırladığı ham veriyi (`data/raw_parquet/`, 24.026.971 satır) kalite kontrolünden geçirir ve **Spark ile kullanılmaya hazır temiz bir veri seti** üretir: `data/clean/weather_clean/`, 23.983.762 satır.

Bulguların ayrıntılı açıklaması: [`veri_kalite_raporu.md`](veri_kalite_raporu.md).

---

## Öğrenci 3 için hızlı başlangıç

**1. Temiz veriyi indir.** Aşağıdaki Google Drive bağlantısındaki `iklim_temiz_veri` klasöründen `weather_clean/` klasörünü ve `stations_metadata_temiz.csv` dosyasını indirip proje kökündeki `data/clean/` altına koy (Drive klasörü zip olarak indirirse zip'i açman yeterli):

```
data/clean/weather_clean/yil=1995/part-0.parquet
data/clean/weather_clean/yil=1996/part-0.parquet
...
data/clean/weather_clean/yil=2025/part-0.parquet
data/clean/stations_metadata_temiz.csv
```

* **Google Drive (`weather_clean/` ve `stations_metadata_temiz.csv`):** https://drive.google.com/drive/folders/1VM-SRVtqG3g6j83D6RXRvurhcOqgSIY6?usp=sharing
* Drive'a erişim yoksa temiz veri, ham veriden [`02_veri_temizleme.ipynb`](02_veri_temizleme.ipynb) çalıştırılarak yeniden üretilebilir (aşağıya bakın).

**2. Spark ile oku.**

```python
from pyspark.sql import SparkSession, functions as F

spark = SparkSession.builder.master("local[*]").getOrCreate()
df = spark.read.parquet("data/clean/weather_clean")     # 'yil' kolonu klasör adından gelir
df.filter(F.col("yil") == 2010).count()                  # yalnızca yil=2010 klasörü okunur
```

> **Windows notu:** Windows'ta Spark, bir klasörü okumak için `winutils.exe` ve `hadoop.dll` ister. Bunlar yoksa `UnsatisfiedLinkError` hatası alınır. Çözüm olarak dosyaları tek tek vermek yeterlidir (Colab ve Linux'ta da çalışır):
>
> ```python
> import glob
> dosyalar = sorted(glob.glob("data/clean/weather_clean/yil=*/*.parquet"))
> df = spark.read.option("basePath", "data/clean/weather_clean").parquet(*dosyalar)
> ```
>
> Çalışan tam örnek ve kontroller: [`spark_okuma_testi.ipynb`](spark_okuma_testi.ipynb).

**3. Analizden önce aşağıdaki "Dikkat edilmesi gerekenler" bölümünü oku.** Temiz veride bazı değerler silinmedi, yalnızca **işaretlendi**; hangi işaretin ne zaman kullanılacağı orada anlatılıyor.

---

## Klasördeki dosyalar

| Dosya | Açıklama |
| :--- | :--- |
| `02_veri_temizleme.ipynb` | Ana notebook: veri profili, eksiklik, tekrar, imkansız değer ve aykırı değer analizi, grafikler, temizleme, öncesi/sonrası karşılaştırma |
| `spark_okuma_testi.ipynb` | Temiz verinin gerçek Spark (PySpark 3.5) ile okunma testi ve örnek aggregation |
| `veri_kalite_raporu.md` | Veri kalite raporu: bulgular, yapılan işlemler, sınırlamalar |
| `requirements.txt` | Gerekli Python paketleri |
| `ciktilar/*.csv` | Kalite tabloları (aşağıda) |
| `ciktilar/grafikler/*.png` | 12 grafik (ana notebook'ta 6.9 ve 8.5 bölümlerinde listelenmiştir) |

### Kalite tabloları (`ciktilar/`)
| Tablo | İçerik |
| :--- | :--- |
| `profil_kolon_eksik.csv`, `profil_bolge.csv`, `profil_yillik.csv` | Temizleme öncesi kolon, bölge ve yıl bazında eksiklik |
| `istasyon_profil.csv` | Her istasyonun kayıt süresi, gün kapsamı ve kolon doluluk oranları |
| `yil_istasyon_tipi.csv` | Yıllara göre istasyon tipi (sıcaklık+yağış / yalnız sıcaklık / yalnız yağış) |
| `kaynak_tahmin_payi.csv`, `kaynak_adlari.csv` | Yıllara göre tahmin/model kaynaklı değer payı ve kaynak kullanımı |
| `yakin_istasyon_ciftleri.csv` | 2 km içindeki 103 istasyon çifti ve kopya testi |
| `imkansiz_deger_kurallari.csv`, `imkansiz_deger_istasyonlari.csv`, `imkansiz_deger_yillik.csv` | Fiziksel kural ihlalleri: kural, istasyon ve yıl bazında |
| `sentinel_degerler.csv` | "Değer yok" kodu (ör. −99.9) adayları |
| `takili_sensor_ozet.csv`, `takili_sensor_serileri.csv` | Takılı sensör: aynı değerin en az 5/7/10 gün tekrarlandığı seriler |
| `ani_sicrama_ozet.csv` | Tek günlük sıcaklık sıçramaları (> 15 °C gidip geri dönen) |
| `aykiri_ozet.csv`, `aykiri_bolge.csv`, `aykiri_ay.csv`, `aykiri_yillik.csv`, `aykiri_en_uc_ornekler.csv` | IQR ve Z-score aykırı değer sonuçları |
| `temizleme_kaydi.csv` | Temizlemede her kuralın kaç değeri/satırı etkilediği |
| `oncesi_sonrasi_bolge.csv`, `oncesi_sonrasi_kolon.csv` | Temizleme öncesi/sonrası karşılaştırma |
| `doldurma_dogruluk_testi.csv` | Doldurma yönteminin doğruluk testi |
| `stations_metadata_temiz.csv` | Temiz istasyon listesi: kayıt süresi, kapsam, kalite sınıfı ve notu (aşağıda) |

---

## Temiz veri seti

| | |
| :--- | :--- |
| **Yer** | `data/clean/weather_clean/` (Hive tarzı yıl bölümlemesi: `yil=YYYY/part-0.parquet`) |
| **Satır** | 23.983.762 (ham veriden 43.209 satır, %0,18 daha az) |
| **İstasyon** | 3.536 |
| **Kolon** | 52 (ham verinin 30 kolonu + 21 işaret kolonu + `yil`) |
| **Boyut** | 188,6 MB (snappy sıkıştırmalı Parquet) |
| **İstasyon listesi** | `data/clean/stations_metadata_temiz.csv` (aynı dosya `ciktilar/` içinde de var) |

### Bölgelere göre satır sayısı
| Bölge | Ham | Temiz | İstasyon |
| :--- | ---: | ---: | ---: |
| Orta Avrupa (`Orta_Avrupa`) | 14.285.082 | 14.242.393 | 1.921 |
| Kuzey Avrupa (`Kuzey_Avrupa`) | 4.612.725 | 4.612.713 | 753 |
| Akdeniz (`Akdeniz`) | 3.177.453 | 3.177.053 | 497 |
| Balkanlar (`Balkanlar`) | 1.264.532 | 1.264.437 | 262 |
| Türkiye (`Turkiye`) | 687.179 | 687.166 | 103 |
| **Toplam** | **24.026.971** | **23.983.762** | **3.536** |

### Kolonlar
Ham verinin 30 kolonu aynı ad ve birimle korunur (veri sözlüğü: ana [README](../README.md)). Eklenen kolonlar:

| Kolon | Tip | Anlamı |
| :--- | :--- | :--- |
| `temp_dolduruldu`, `tmin_dolduruldu`, `tmax_dolduruldu` | boolean | Değer ölçülmedi, en çok 2 günlük bir boşlukta **tahmin edilerek dolduruldu** (`*_source` = `interpolasyon`) |
| `temp_aykiri`, `tmin_aykiri`, `tmax_aykiri`, `prcp_aykiri`, `rhum_aykiri`, `wspd_aykiri`, `pres_aykiri` | boolean | **Güçlü aykırı değer**: istasyon + ay grubunda hem IQR 3 hem \|z\| > 3 dışında; sıcaklıkta ayrıca bir günde 15 °C'den fazla sıçrayıp ertesi gün geri dönen değer. Hata da olabilir, gerçek ekstrem olay da |
| `temp_tahmin`, `tmin_tahmin`, `tmax_tahmin`, `rhum_tahmin`, `prcp_tahmin`, `snwd_tahmin`, `wspd_tahmin`, `wpgt_tahmin`, `pres_tahmin`, `tsun_tahmin`, `cldc_tahmin` | boolean | Değerin kaynağında **hava tahmini / model çıktısı** var (`dwd_mosmix`, `metno_forecast`) ya da değer böyle bir kaynaktan doldurulmuş; istasyon gözlemi değil |
| `yil` | integer | Yıl (klasör adından gelir) |

Değişen değerler:
* `elevation`: rakımı kaynakta yanlışlıkla 0 girilmiş 6 iç bölge istasyonunda boş (`null`).
* Hatalı olduğu kesin değerler (ör. `tmin > tmax`, %0 nem, −99.9 kodu, takılı sensörün günlerce tekrarladığı değer) boş yapıldı; aynı satırdaki diğer ölçümler korundu.

### İstasyon listesi (`stations_metadata_temiz.csv`)
Ham istasyon listesinin kolonlarına ek olarak:

| Kolon | Anlamı |
| :--- | :--- |
| `gun_sayisi`, `ilk_tarih`, `son_tarih` | Temiz verideki kayıt sayısı ve dönemi |
| `kayit_yili` | İlk ve son kayıt arasındaki süre (yıl) |
| `gun_kapsam_%` | Bu sürede kaydı olan günlerin oranı |
| `temp_olculen_%`, `prcp_olculen_%` | Satırların ne kadarında sıcaklık (dolgu hariç) / yağış ölçülmüş |
| `kalite_sinifi` | `A: uzun ve sürekli` (≥ 20 yıl, kapsam ≥ %90; 1.438 istasyon), `B: orta` (≥ 5 yıl, ≥ %70; 1.500), `C: kısa veya kesintili` (598), `veri yok` (100) |
| `kalite_notu` | Bölge dışı, kopya, hatalı rakım, takılı sensör gibi açıklamalar |

Kısa kayıtlı ve kesintili istasyonlar **silinmedi**: ölçümleri hatalı değil, yalnızca her analize uygun değil. Hangi sınıfın kullanılacağı analizin amacına göre seçilir.

---

## Dikkat edilmesi gerekenler

1. **2021 ve sonrasında değerlerin yaklaşık yarısı model çıktısı.** Sıcaklık ve yağış değerlerinin 2017'ye kadar %0'ı, 2018–2020'de %2–19'u, 2021–2025'te %44–56'sı tahmin kaynaklı. **Uzun dönem trend analizlerinde** `*_tahmin = False` filtresi kullanılmalı ya da sonuçlar iki şekilde karşılaştırılmalıdır; aksi halde 2021'deki kaynak değişimi iklim değişimi gibi görünebilir.
2. **Doldurulan değerler.** `tmin` %3,5, `tmax` %2,9, `temp` %0,2 oranında doldurulmuştur. Doğruluk testinde ortalama hata 0,6–1,4 °C ve sistematik sapma yok, yani ortalamaları ve trendleri bozmaz. Ölçülmüş değerle çalışmak isteyen analizler `*_dolduruldu = False` filtresini kullanabilir.
3. **Aykırı değerler silinmedi.** Örneğin Funchal'daki 34,4 °C (9 Ağustos 2016) gerçek bir sıcak hava dalgası, Siracusa'daki martta 54,7 °C ise büyük olasılıkla hata; ikisi de `*_aykiri = True`. **Ekstrem olay, rekor ya da en yüksek/en düşük değer hesaplayan analizler bu işareti mutlaka dikkate almalı.** Bu değerler verinin çok küçük bir kısmıdır (sıcaklıkta %0,03, en çok rüzgârda %0,24); ortalama gibi genel istatistikleri pratikte etkilemez.
4. **Kayıt olmayan günler satır olarak eklenmedi.** İstasyonların ilk ve son kaydı arasında yaklaşık 3,9 milyon istasyon-gün (%14) hiç yok; en düşük gün kapsamı Balkanlar'da (%55). İstasyon sayısı yıldan yıla değiştiği için bölge ortalamalarında istasyon sayısının değişimi de dikkate alınmalı.
5. **Orta Avrupa'da sıcaklık eksikliği yüksek (~%24).** Nedeni, birçok Alman istasyonunun 2005–2020 arasında yalnızca yağış vermesi; bu eksiklik doldurulmadı.
6. **Rüzgâr hızı** sağa çarpık dağıldığı için en çok aykırı işareti alan kolon (%0,24); rüzgâr aykırıları ayrıca yorumlanmalı.
7. **Uzun dönem trend için istasyon seçimi.** 30 yıllık trend analizinde `kalite_sinifi` = `A` istasyonları önerilir. Ancak `A` sınıfı Orta Avrupa'da yoğun (1.031 istasyon), Türkiye'de 28, Balkanlar'da 33 istasyon var; bölge sonuçları istasyon sayısıyla birlikte verilmeli. Aylık ortalama hesaplarken WMO'nun önerdiği gibi ayda 10'dan fazla eksik günü (ya da 5'ten fazla art arda eksik günü) olan istasyon-ayları dışarıda bırakmak iyi bir pratiktir.

**Örnek filtreler (Spark):**
```python
olculen_temp = df.filter(~F.col("temp_tahmin") & ~F.col("temp_dolduruldu"))   # yalnızca gerçek ölçüm
trend_icin   = df.filter(~F.col("temp_tahmin"))                                # model çıktısı hariç
ekstrem_icin = df.filter(~F.col("tmax_aykiri"))                                # şüpheli uçlar hariç

ist = spark.read.csv("data/clean/stations_metadata_temiz.csv", header=True)
trend_ist = df.join(ist.filter(F.col("kalite_sinifi").startswith("A")).select("station"), "station")  # uzun ve sürekli istasyonlar
```

---

## Uygulanan temizleme kuralları (özet)

| # | Sorun | İşlem | Etkilenen |
| :--- | :--- | :--- | ---: |
| 0 | Çalışma bölgesi dışındaki istasyon (Wallis ve Futuna, Pasifik) | Satırlar silindi | 21.635 satır |
| 1 | Tam kopya istasyon (2 çift) | Önce uzun kayıtlı istasyonun boş ölçümleri kısa olandan tamamlandı (4.654 değer), sonra kısa istasyonun satırları silindi | 21.054 satır |
| 2 | Yağışı kopya istasyon (6 çift) | Uzun kayıtlı istasyonda o gün yağış ölçümü varsa kısa istasyonun yağışı boşaltıldı | 9.085 değer |
| 3–8 | Fiziksel sınır dışı, `tmin > tmax`, `temp` aralık dışı, `wspd > wpgt`, güneşlenme > gün uzunluğu, %0 nem | Değer(ler) boşaltıldı | 35.528 değer |
| 9 | Takılı sensör: aynı değer en az 10 gün aynen tekrarlanıyor (%100 nem, 0 rüzgâr ve 0 yağış hariç) | Değer boşaltıldı | 4.234 değer |
| 10 | En çok 2 günlük sıcaklık boşlukları | Dolduruldu ve işaretlendi (3–9. kurallarla boşaltılan hatalı değerler doldurulmadı) | 1.265.017 değer |
| 11 | Güçlü aykırı değer ya da tek günlük sıcaklık sıçraması (> 15 °C gidip geri dönen) | İşaretlendi (silinmedi) | 68.520 değer |
| 12 | Tahmin/model kaynaklı değer | İşaretlendi (silinmedi) | 0,8–4,3 milyon (kolona göre) |
| 13 | Hiç ölçülmüş değeri kalmayan satır | Satır silindi | 520 satır |
| 14 | Rakımı yanlışlıkla 0 girilmiş 6 istasyon | `elevation` boşaltıldı | 19.370 satır |

Kural bazında tam sayılar: `ciktilar/temizleme_kaydi.csv`. Gerekçeler: [`veri_kalite_raporu.md`](veri_kalite_raporu.md).

---

## Notebook'u yeniden çalıştırma

**Gerekenler:** Python 3.11+, `pip install -r 02_veri_temizleme/requirements.txt`. Spark testi için ayrıca Java (PySpark 3.5 için Java 8/11/17).

1. Rim'in ham verisini (`raw_parquet/`, 31 dosya) Drive'dan indirip `data/raw_parquet/` altına, `stations_metadata.csv` dosyasını da `data/` altına koy (bağlantı: ana [README](../README.md)).
2. `02_veri_temizleme.ipynb` notebook'unu baştan sona çalıştır. Notebook, proje kökünü (`data/` klasörünü içeren klasör) kendisi bulur.
   * Komut satırından: `jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=5400 02_veri_temizleme.ipynb`
   * Süre: yaklaşık 15–20 dakika (temizleme adımı veriyi yıl yıl işler).
3. Çıktılar: `ciktilar/` (tablolar ve grafikler), `data/clean/weather_clean/` ve `data/clean/stations_metadata_temiz.csv`.
4. İsteğe bağlı: `spark_okuma_testi.ipynb` ile temiz veriyi Spark'ta doğrula.

Ham dosyalar hiçbir adımda değiştirilmez. Notebook yalnızca kendi oluşturduğu `data/clean/` klasörlerini siler ve yeniden yazar.
