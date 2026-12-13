# Veri Kalite Raporu

**Proje 11: Hava Durumu ve İklim Büyük Veri Analizi** · Öğrenci 2: Veri Temizleme ve Kalite Kontrolü

Bu rapor, Meteostat'tan derlenen 1995–2025 günlük istasyon verisinin (Öğrenci 1) kalite kontrolünü ve temizlenmesini özetler. Tüm sayılar [`02_veri_temizleme.ipynb`](02_veri_temizleme.ipynb) notebook'unun çıktılarıdır; ayrıntılı tablolar `ciktilar/` klasöründedir.

---

## 1. Özet

| | Temizleme öncesi | Temizleme sonrası |
| :--- | ---: | ---: |
| Satır | 24.026.971 | 23.983.762 |
| İstasyon (verisi olan) | 3.540 | 3.536 |
| Kolon | 30 | 52 |
| Eksik `tmin` / `tmax` / `temp` | %20,0 / %19,3 / %15,6 | %17,3 / %17,1 / %15,4 |
| İmkansız değer ihlali | 15.936 | 0 |
| Takılı sensör değeri (≥ 10 gün aynı) | 4.358 | 0 |
| İstasyon-gün tekrarı | 0 | 0 |

**Ana bulgular:**
1. **Veri genel olarak güvenilir.** Satır tekrarı yok; fiziksel olarak imkansız değerler verinin yalnızca ~%0,07'si.
2. **Eksiklik yüksek ama rastgele değil.** Eksik sıcaklığın %95'i, istasyonun o yıl hiç sıcaklık vermediği dönemlerden geliyor (çoğu Almanya, 2005–2020).
3. **2021'de veri kaynağı değişiyor.** 2021–2025'te değerlerin %44–56'sı hava tahmini/model çıktısı. Trend analizlerini doğrudan etkileyen en önemli kalite sorunu bu.
4. **Hatalı istasyon kayıtları:** Çalışma bölgesi dışında 2 istasyon (Pasifik), 8 kopya istasyon çifti, rakımı yanlış girilmiş 6 istasyon ve sensörü haftalarca aynı değeri gönderen 80 istasyon bulundu.
5. **Aykırı değerler hem hata hem gerçek olay içeriyor.** Bu yüzden silinmedi, işaretlendi.

---

## 2. Veri ve yöntem

* **Girdi:** `data/raw_parquet/weather_YYYY.parquet` (31 dosya, 30 kolon) ve `data/stations_metadata.csv` (3.636 istasyon).
* **Araçlar:** Python, pandas, pyarrow (yıl yıl, yalnızca gereken kolonları okuyarak), matplotlib; doğrulama için PySpark 3.5.
* **İlke:** Ham dosyalar değiştirilmez. Kesin hatalı **değerler** boşaltılır (satır silinmez, aynı satırdaki geçerli ölçümler korunur). Hata mı gerçek olay mı olduğu bilinemeyen değerler silinmez, **işaretlenir**.

İncelenen kalite boyutları:

| Kontrol | Yöntem |
| :--- | :--- |
| Eksik değer | Kolon, bölge, yıl ve istasyon-yıl bazında eksik oranı; eksik istasyon-gün (ilk ve son kayıt arası) |
| Tekrar | Tam satır tekrarı, aynı istasyon–gün; 2 km içindeki istasyon çiftlerinde ortak günlerde aynı ölçüm oranı |
| Hatalı istasyon kaydı | Konum (çalışma bölgesi kutusu, ülke merkezine uzaklık), rakım, boş/tekrarlanan bilgi |
| İmkansız değer | Fiziksel sınırlar ve kolonlar arası tutarlılık kuralları; "değer yok" kodları |
| Zamansal tutarlılık | Takılı sensör (aynı değerin ≥ 10 gün tekrarı), tek günlük sıcaklık sıçramaları |
| Aykırı değer | İstasyon + ay grubunda IQR (1,5 ve 3) ve Z-score (\|z\| > 3) |
| İstasyon kalitesi | Kayıt süresi ve gün kapsamına göre kalite sınıfı |
| Kaynak | `*_source` kolonlarında tahmin/model kaynaklı değerler |

---

## 3. Bulgular

### 3.1 Eksik değerler

![Kolon bazında eksik oranı](ciktilar/grafikler/01_eksik_kolon.png)

* Sıcaklık kolonları en dolu olanlar (%16–20 eksik); güneşlenme (`tsun`), kar (`snwd`) ve rüzgâr hamlesi (`wpgt`) %76–84 eksik. Bu kolonları her istasyon ölçmüyor.
* Orta Avrupa'da sıcaklığın ~%24'ü eksik; diğer bölgelerde %1,5–4,4.

![Eksik sıcaklığın kaynağı](ciktilar/grafikler/03_sicaklik_eksikligi_kaynak.png)

* **Neden:** Eksik `temp` değerlerinin %95,4'ü, sıcaklığın hiç olmadığı 10.390 istasyon-yılından (811 istasyon) geliyor. Bu istasyonlar o yıllarda yalnızca yağış vermiş (yağış %94 dolu). Satırların %91'i Almanya'da, ağırlıkla 2005–2020'de.
* İstasyon tipi bunu açıklamıyor: hiç sıcaklık ölçmeyen 12 istasyon, eksik sıcaklığın yalnızca %0,6'sı.
* **Eksik günler:** İstasyonların ilk ve son kaydı arasında 3.896.789 istasyon-gün (%14) hiç satır yok. Gün kapsamı en düşük bölge Balkanlar (%55); 300 istasyonun kapsamı %50'nin altında.

![Yıl ve kolon bazında eksiklik](ciktilar/grafikler/02_eksik_yil_kolon.png)

### 3.2 Tahmin / model kaynaklı değerler

![Tahmin kaynaklı değer payı](ciktilar/grafikler/04_tahmin_kaynagi_payi.png)

* `dwd_mosmix` (Almanya Meteoroloji Servisi tahmin modeli) ve `metno_forecast` (Norveç) istasyon gözlemi değil, hava tahminidir.
* Sıcaklık ve yağışta bu kaynakların payı 2017'ye kadar %0, 2018–2020'de %2–19, **2021–2025'te %44–56**.
* 2021'de eksiklikteki ani düşüş gerçek bir ölçüm artışı değil; boşluklar model çıktısıyla doldurulmuş. Bu, uzun dönem trend analizinde yapay bir kırılma yaratabilir.

### 3.3 Tekrarlanan kayıtlar ve hatalı istasyon kayıtları

* **Satır tekrarı yok:** 31 yılın hiçbirinde tam satır ya da istasyon–gün tekrarı yok.
* **Kopya istasyonlar:** 2 km içindeki 103 çiftin 8'inde ortak günlerde ölçümler büyük ölçüde aynı (39.856 istasyon-gün iki kez sayılıyor):
  * **Tam kopya (2 çift):** Braunlage (`10452`/`D0656`), Weihenstephan (`10863`/`D5404`); sıcaklık ve yağış %100'e yakın aynı.
  * **Yağışı kopya (6 çift):** Westdorpe/Wilhelminadorp, Bologna, Rijeka, Tirana, Kenitra, El Arish; yağışlı günlerde yağış %96–99 aynı, sıcaklık farklı.
  * Diğer 95 yakın çift, aynı şehirdeki farklı ölçüm noktaları; korundu.
* **Çalışma bölgesi dışındaki istasyonlar:** Wallis ve Futuna (`91753`, `91754`), Pasifik Okyanusu'nda, Avrupa'ya ~16.000 km uzakta; 21.635 satır. İstasyonlar ülke koduna (FR) göre seçildiği için veriye girmiş ve `Orta_Avrupa`'ya atanmışlar. Çalışma bölgesi enlem 20°–82°, boylam −35°–50° kutusuyla tanımlandı (Avrupa, Akdeniz, Kuzey Afrika kıyısı, Atlantik adaları ve Svalbard).
* **Hatalı rakım:** 6 iç bölge istasyonunda rakım 0 girilmiş (Madrid-Colmenar, Pozarane, Topolcani, Strumica, Hakkari, Zagora); gerçek rakımları yüzlerce metre. Diğer rakım ve koordinatlar gerçekçi (ör. Hollanda polderleri −5 m, Jungfraujoch 3.580 m).

### 3.4 İmkansız meteorolojik değerler

![İmkansız ve şüpheli değerler](ciktilar/grafikler/05_imkansiz_degerler.png)

| Kural | İhlal | Not |
| :--- | ---: | :--- |
| `temp`, `tmin`–`tmax` aralığının 1 °C'den fazla dışında | 9.098 | Üçte biri tek istasyondan (Stora Spaansberget, SE) |
| Ortalama rüzgâr > en yüksek hamle (`wspd > wpgt`) | 4.396 | %99,5'i 2018 ve sonrası (tahmin kaynaklarının dönemi) |
| `tmin > tmax` | 2.318 | En çok İngiltere'de (min/max farklı 24 saatlik dönemlerde okunuyor) |
| Güneşlenme > astronomik gün uzunluğu | 105 | 83'ü 2021'de |
| `tmax` > 55 °C | 14 | Hepsi 2021 ve sonrası |
| `tmin` < −60 °C | 4 | −99.9 / −99.0 "değer yok" kodları |
| Rüzgâr hamlesi > 410 km/sa | 1 | 412,6 km/sa (Rota, 1995) |
| %0 nem (şüpheli) | 52 | Açık deniz istasyonları; sensör arızası |

Nem > %100, negatif yağış, aşırı basınç gibi diğer fiziksel sınırlarda ihlal yok. "Değer yok" kodu olarak yalnızca `tmin` = −99.9 bulundu. `pres` = 999.9 kod değil: komşu değerlerle (999.8, 1000.0) aynı sıklıkta geçiyor.

### 3.5 Takılı sensörler ve ani sıçramalar (zamansal tutarlılık)

Fiziksel sınırların içinde kalan ama zaman içinde imkansız davranan değerler, her istasyonun günlük serisi incelenerek arandı.

![Takılı sensör örneği](ciktilar/grafikler/12_takili_sensor_ornegi.png)

* **Takılı sensör:** Bir değerin 0,1 hassasiyetle en az 10 gün art arda aynen tekrarlanması. Doğal olarak tekrarlanabilen %100 nem (sis), 0 rüzgâr ve 0 yağış hariç tutuldu. 80 istasyonda 229 seri, 4.358 değer:
  * Ancona (`16190`, İtalya): 74 gün boyunca her gün 23,9 °C, %52 nem, 1008,5 hPa ve 13,0 km/sa; kasım–ocak aylarında, yani kışın.
  * Monte Terminillo (`16219`): 79 gün boyunca `temp`, `tmin` ve `tmax` tam 0,0 °C.
  * Zenica (`14549`): 2025 yazında 77 gün boyunca %3 nem.
* **Tek günlük sıçrama:** Bir günde 15 °C'den fazla değişip ertesi gün aynı yönde geri dönen sıcaklık (ör. −5 → −25 → −6): `temp` 56, `tmin` 515, `tmax` 307 değer. `temp` sıçramalarının %88'i kasım–mart aylarında ve yarısı Kuzey Avrupa'da; kutup ve dağ istasyonlarındaki ani kış soğumalarıyla uyumlu olduğu için gerçek olay olabilirler.

### 3.6 Aykırı değerler

Her değer, kendi **istasyonu ve takvim ayı** grubunun dağılımıyla karşılaştırıldı; böylece mevsim ve iklim farkları aykırı sayılmadı. En az 30 değeri olan gruplar test edildi. Yağış yalnızca yağışlı günlerde ve log dönüşümüyle incelendi. **Güçlü aykırı** = hem IQR 3 hem \|z\| > 3 dışında.

![Aykırı değer yöntemleri](ciktilar/grafikler/06_aykiri_yontemler.png)

| Kolon | IQR 1,5 | \|z\| > 3 | Güçlü aykırı |
| :--- | ---: | ---: | ---: |
| `temp` | %0,95 | %0,32 | 4.212 |
| `tmin` | %0,96 | %0,33 | 5.177 |
| `tmax` | %0,95 | %0,30 | 6.097 |
| `prcp` | %0,16 | %0,11 | 183 |
| `rhum` | %1,16 | %0,48 | 13.635 |
| `wspd` | %2,38 | %0,94 | 38.402 |
| `pres` | %0,80 | %0,29 | 895 |

* İki yöntem büyük ölçüde aynı değerleri buluyor: yağış dışında \|z\| > 3 aykırılarının %99'undan fazlası IQR 1,5 ile de işaretli (yağışta %76).
* Rüzgâr sağa çarpık dağıldığı için en çok aykırı veren kolon.
* Sıcaklık ve nem aykırıları kışın daha sık (soğuk hava dalgaları); yıllara göre belirgin artış yok.

![Aynı yöntem hem hatayı hem gerçek olayı yakalıyor](ciktilar/grafikler/08_aykiri_ornek_hata_ve_olay.png)

* **Kesin hatalar:** Tunus'ta nisan–mayısta −45 °C (Jendouba, Gabes, Sfax), Kuzey Denizi platformunda −52 °C, Madeira ve Sicilya'da yaz ortasında 0,0 °C, Siracusa'da martta 54,7 °C, 878–915 hPa deniz seviyesi basıncı.
* **Gerçek olaylar:** Funchal'da 9 Ağustos 2016'da 34,4 °C (z = 10,2), Madeira'daki sıcak hava dalgası ve orman yangınları günü.

Sonuç: Aykırı değer otomatik olarak hata sayılamaz. Fiziksel sınırların içinde kalan aykırılar silinmedi, işaretlendi.

---

## 4. Temizleme

| # | Sorun | İşlem | Etkilenen |
| :--- | :--- | :--- | ---: |
| 0 | Çalışma bölgesi dışındaki istasyon | Satırlar silindi | 21.635 satır |
| 1 | Tam kopya istasyon | Önce uzun kayıtlı istasyonun boş ölçümleri kısa olandan tamamlandı (4.654 değer: 3.144 kar, 1.240 güneşlenme, 266 rüzgâr, 4 diğer), sonra kısa istasyonun satırları silindi | 21.054 satır |
| 2 | Yağışı kopya istasyon | Uzun kayıtlı istasyonda o gün yağış ölçümü varsa kısa istasyonun yağışı boşaltıldı | 9.085 değer |
| 3–8 | İmkansız değerler (3.4) | Değer boşaltıldı; çelişen çiftlerde, hangisinin hatalı olduğu bilinemediği için ikisi de | 35.528 değer |
| 9 | Takılı sensör (3.5) | Değer boşaltıldı (3.5'teki 4.358'den az: bölge dışı istasyonun serileri ve yıl sınırında bölünüp 10 günün altına düşen parçalar hariç) | 4.234 değer |
| 10 | En çok 2 günlük sıcaklık boşlukları | Dolduruldu, `*_dolduruldu` ile işaretlendi; 3–9. kurallarla boşaltılan hatalı değerler doldurulmadı | 1.265.017 değer |
| 11 | Güçlü aykırı değer (3.6) ve tek günlük sıcaklık sıçraması (3.5) | `*_aykiri` ile işaretlendi | 68.520 değer |
| 12 | Tahmin/model kaynaklı değer (ve bunlardan üretilen dolgular) | `*_tahmin` ile işaretlendi | 0,8–4,3 milyon (kolona göre) |
| 13 | Hiç ölçülmüş değeri kalmayan satır (çoğu bütün sensörleri takılan günler) | Satır silindi | 520 satır |
| 14 | Rakımı yanlışlıkla 0 girilmiş istasyon | `elevation` boşaltıldı | 19.370 satır |

![Temizlemede yapılan işlemler](ciktilar/grafikler/10_temizleme_islemleri.png)

**Eksik veri neden genel olarak doldurulmadı?** Eksikliğin büyük kısmı, istasyonun aylarca ya da yıllarca hiç ölçüm yapmadığı dönemlerden geliyor. Bunları komşu istasyonlardan veya ortalamalardan üretmek, ölçülmemiş değeri ölçülmüş gibi gösterir ve trend analizlerini bozar. Yalnızca 1–2 günlük kısa sıcaklık boşlukları dolduruldu, çünkü sıcaklık günden güne yavaş değişir. Yağış süreksiz olduğu için hiç doldurulmadı.

**Kısa kayıtlı ve kesintili istasyonlar neden silinmedi?** 300 istasyonun gün kapsamı %50'nin altında, 70 istasyonun kaydı 1 yıldan kısa. Ölçümleri hatalı değil; yalnızca uzun dönem trend gibi bazı analizlere uygun değiller. Silmek bölge ve ay ortalamaları için geçerli veriyi kaybettirirdi. Bunun yerine temiz istasyon listesine kayıt süresi, gün kapsamı ve kalite sınıfı eklendi:

| Sınıf | Koşul | İstasyon | Ne için uygun |
| :--- | :--- | ---: | :--- |
| `A: uzun ve sürekli` | ≥ 20 yıl ve gün kapsamı ≥ %90 | 1.438 | Uzun dönem trend |
| `B: orta` | ≥ 5 yıl ve gün kapsamı ≥ %70 | 1.500 | Bölge/ay ortalamaları, makine öğrenmesi |
| `C: kısa veya kesintili` | Diğerleri | 598 | Yalnızca o dönemin genel istatistikleri |
| `veri yok` | Temiz veride kaydı yok | 100 | — |

`A` sınıfı Orta Avrupa'da yoğun (1.031); Türkiye'de 28, Balkanlar'da 33 istasyon var.

**Doldurma yöntemi:** O gün `temp` ölçülmüşse `tmin` = `temp` + komşu günlerdeki (`tmin` − `temp`) farkının interpolasyonu (`tmax` için aynısı); `temp` doldurulurken referans o günün (`tmin`+`tmax`)/2 değeridir. Referans da yoksa komşu günlerden doğrusal interpolasyon yapıldı. Sıcaklık tutarlılığını bozan 46 dolgu geri alındı. Hatalı olduğu için boşaltılan (imkansız ya da takılı sensör) değerler doldurulmadı; tahmin kaynaklı değerlerden üretilen dolgular `*_tahmin` ile işaretlendi.

**Çıktı:** `data/clean/weather_clean/` (yıl bölümlemeli Parquet, 188,6 MB). Spark ile okunduğu ve tüm kontrollerin geçtiği [`spark_okuma_testi.ipynb`](spark_okuma_testi.ipynb) ile doğrulandı.

---

## 5. Temizleme öncesi / sonrası

![Eksik değer oranı: öncesi ve sonrası](ciktilar/grafikler/09_oncesi_sonrasi_eksik.png)

* Satır: 24.026.971 → 23.983.762 (−%0,18). Silinen satırların yaklaşık yarısı Pasifik istasyonlarından, yarısı kopya istasyonlardan.
* Sıcaklık eksikliği azaldı (`tmin` %20,0 → %17,3); diğer kolonlarda eksiklik en çok 0,1 puan arttı (boşaltılan hatalı değerler).
* **Ölçülmüş değerlerin dağılımı korundu:** ortalamalar ve standart sapmalar en çok 0,1 değişti. Yalnızca hatalı uçlar kesildi:

| Kolon | Önce | Sonra (ölçülmüş) |
| :--- | ---: | ---: |
| `tmin` en düşük | −99,9 °C | −54,0 °C |
| `tmax` en yüksek | 65,0 °C | 54,7 °C (aykırı olarak işaretli) |
| `wpgt` en yüksek | 412,6 km/sa | 374,0 km/sa |
| `tsun` en yüksek | 1.428 dk | 1.095 dk |
| `rhum` en düşük | %0 | %1 |

### Doldurma doğruluk testi

2015 verisinde gerçekten ölçülmüş değerler gizlendi, aynı yöntemle yeniden tahmin edildi ve gerçek değerle karşılaştırıldı. İki boşluk türü denendi: rastgele tek günler ve art arda 2 gün (her biri kolon başına 10–13 bin değer).

![Doldurma yönteminin doğruluğu](ciktilar/grafikler/11_doldurma_dogrulugu.png)

| Kolon | Boşluk | Ortalama mutlak hata | Düz interpolasyon | Sistematik sapma | 1 °C içinde |
| :--- | :--- | ---: | ---: | ---: | ---: |
| `temp` | 1 gün | 0,59 °C | 1,11 °C | 0,00 °C | %85 |
| `temp` | 2 gün | 0,66 °C | 1,36 °C | 0,00 °C | %81 |
| `tmin` | 1 gün | 1,31 °C | 1,57 °C | 0,01 °C | %53 |
| `tmin` | 2 gün | 1,42 °C | 1,81 °C | −0,03 °C | %49 |
| `tmax` | 1 gün | 1,18 °C | 1,68 °C | 0,00 °C | %57 |
| `tmax` | 2 gün | 1,30 °C | 1,95 °C | −0,02 °C | %52 |

Kullanılan yöntem hatayı düz interpolasyona göre %16–51 azaltıyor (2 günlük boşlukta hata biraz artıyor ama fark korunuyor) ve sistematik sapma yaratmıyor; doldurma ortalamaları ve trendleri bozmaz.

---

## 6. Sınırlamalar ve sonraki adımlar için öneriler

1. **Tahmin kaynaklı değerler (2021+)** silinmedi, işaretlendi. Trend ve iklim değişimi analizlerinde `*_tahmin = False` ile sonuçlar karşılaştırılmalı (Öğrenci 3 ve 5).
2. **Aykırı değerler** yalnızca istatistiksel olarak işaretlendi. Hata ile gerçek olayı kesin ayırmak için aynı gün yakın istasyonlarla karşılaştırma (komşu istasyon testi) yapılabilir. Ekstrem olay sınıflandırmasında (Öğrenci 4) `*_aykiri` işaretli değerler ayrıca incelenmeli; Jendouba −45,1 °C ve 878 hPa gibi fiziksel sınırların içinde kalan ama açıkça hatalı değerler hâlâ veride.
3. **Eksik günler** satır olarak eklenmedi. Zaman serisi modellerinde (Öğrenci 4) tarih takvimiyle birleştirme gerekebilir.
4. **İstasyon sayısı yıldan yıla değişiyor** (1995'te 1.238, 2021–2025'te 3.350–3.500). Bölge ortalamalarında istasyon değişiminin etkisi için sabit istasyon kümesi kullanılabilir.
5. **`tmin > tmax` kuralı** İngiltere'deki 09–09 UTC okuma düzeninden kaynaklanan bazı gerçek değerleri de boşaltmış olabilir; etkilenen değer sayısı küçük (2.318).
6. **Güneşlenme kontrolü** standart astronomik gün uzunluğu formülüyle (atmosferik kırılma dahil, +30 dk tolerans) yapıldı; dağlık bölgelerde ufuk etkisi hesaba katılmadı.
7. **Takılı sensör kontrolü** yalnızca birebir aynı değerin en az 10 gün tekrarını yakalar. Daha kısa takılmalar ya da çok az oynayan (ör. ±0,1) arızalı sensörler veride kalmış olabilir. Temizlik veriyi yıl yıl işlediği için yılbaşını kesen birkaç seri iki parçaya bölünüp eşiğin altında kaldı: temiz veride 10 günü aşan aynı değer serisi olarak 6 istasyonda toplam 71 değer var (sıcaklık ve nem).
8. **Kısa kayıtlı istasyonlar** silinmedi; analizin amacına göre `kalite_sinifi` ile seçilmeli (bkz. 4. bölüm).
