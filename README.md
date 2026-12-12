# Proje 11: Hava Durumu ve İklim Büyük Veri Analizi

## Proje Özeti
* **Problem:** Uzun yıllara ait büyük meteorolojik veri üzerinden iklim ve ekstrem olay örüntülerini incelemek.
* **Araştırma Sorusu:** Büyük hacimli tarihsel veri iklim eğilimlerini nasıl görünür kılar?

## Ekip ve Görev Dağılımı
| Rol | Öğrenci | Görev | Klasör |
| :--- | :--- | :--- | :--- |
| Öğrenci 1 | **Rim** | Çok yıllı hava durumu veri setini hazırlar. | `01_veri_hazirlama/` |
| Öğrenci 2 | *(Eklenecek)* | Eksik istasyon/gün kayıtlarını temizler ve kalite kontrolü yapar. | `02_veri_temizleme/` |
| Öğrenci 3 | *(Eklenecek)* | Spark ile bölge, yıl, ay ve istasyon bazlı aggregation yapar. | `03_spark_aggregation/` |
| Öğrenci 4 | *(Eklenecek)* | Sıcaklık/yağış tahmini veya ekstrem olay sınıflandırması geliştirir. | `04_makine_ogrenmesi/` |
| Öğrenci 5 | *(Eklenecek)* | Uzun dönem trend görselleştirmesi ve dosya formatı performans karşılaştırması yapar. | `05_gorsellestirme_benchmark/` |

---

## Veri Seti Özeti (Öğrenci 1: Rim)
* **Veri Kaynağı:** Meteostat Açık Meteoroloji Arşivi (`data.meteostat.net` — WMO / NOAA / ulusal meteoroloji istasyonları)
* **Kapsam:** Türkiye, Akdeniz, Balkanlar, Orta Avrupa ve Kuzey Avrupa (35 ülke)
* **Zaman Aralığı:** 1995 – 2025 (**31 yıl, günlük ölçümler**)
* **Toplam Satır Sayısı:** **24.026.971 satır**
* **Ham Parquet Boyutu:** **182,2 MB** (31 adet yıllık Parquet dosyası)

### Bölgelere Göre Satır Dağılımı
| Bölge | Satır Sayısı |
| :--- | ---: |
| Orta Avrupa (`Orta_Avrupa`) | 14.285.082 |
| Kuzey Avrupa (`Kuzey_Avrupa`) | 4.612.725 |
| Akdeniz (`Akdeniz`) | 3.177.453 |
| Balkanlar (`Balkanlar`) | 1.264.532 |
| Türkiye (`Turkiye`) | 687.179 |
| **Toplam** | **24.026.971** |

### Büyük Veri Setine Erişim
* **Google Drive (`raw_parquet/`):** https://drive.google.com/drive/folders/1dD5megAAbOb7hSbtvk_mDvgWNLVfMP9w?usp=sharing
* **Küçük Örnek Veri:** `01_veri_hazirlama/sample_weather.csv` (~15.500 satır)

### Veri Sözlüğü (Kolonlar)
| Kolon | Açıklama | Birim |
| :--- | :--- | :--- |
| `station` | İstasyon ID | Metin |
| `date` | Ölçüm tarihi | YYYY-AA-GG |
| `temp` / `tmin` / `tmax` | Günlük ortalama, min, max sıcaklık | °C |
| `rhum` | Günlük ortalama bağıl nem | % |
| `prcp` | Günlük toplam yağış | mm |
| `snwd` | Kar kalınlığı | mm |
| `wspd` / `wpgt` | Ortalama rüzgar hızı ve maks. rüzgar hamlesi | km/sa |
| `pres` | Deniz seviyesi hava basıncı | hPa |
| `tsun` | Günlük güneşlenme süresi | Dakika |
| `cldc` | Bulutluluk oranı | Okta |
| `*_source` | İlgili ölçümün resmi veri kaynağı (`ghcnd`, `dwd_daily`, `isd_lite` vb.) | Metin |
| `station_name` / `country` / `bolge` | İstasyon adı, ülke kodu ve coğrafi bölge | Metin |
| `latitude` / `longitude` / `elevation` | Enlem, boylam ve rakım | Derece / Metre |
