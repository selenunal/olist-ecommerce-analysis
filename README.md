# olist-ecommerce-analysis
E-commerce sales, customer and logistics analysis with SQL, Python and Power BI
# Olist E-Ticaret Analizi: Büyüme, Sadakat ve Teslimat

Brezilya'nın e-ticaret platformu Olist'in ~100 bin siparişlik gerçek verisiyle uçtan uca bir **veri ve iş analizi** projesi. Belirsiz bir iş sorusundan başlayıp veri temizleme, SQL analizi, Power BI dashboard'u ve önceliklendirilmiş iş önerilerine kadar ilerler.

![Dashboard](dashboard/olist_dashboard.png)

---

## İş Problemi

Ticari direktörün sorusu:

> *"Sipariş sayımız artıyor ama büyümenin sağlıklı olup olmadığından emin değilim. Müşterilerimiz geri geliyor mu, memnunlar mı? Önümüzdeki dönem nereye odaklanmalıyız?"*

Bu soru 5 ölçülebilir alt soruya ve 14 KPI'ya dönüştürüldü → [Problem tanımı](docs/problem_statement.md)

## Ana Bulgular

1. **Büyüme durmuş.** Yıllık bazda satışlar %141 artmış görünse de büyümenin tamamı 2017'de gerçekleşti; 2018'de aylık sipariş sayısı yatay seyrediyor.
2. **Müşteriler geri gelmiyor.** Gerçek tekrar alım oranı yalnızca **%2,1**. Siparişlerin %94'ü ilk kez alışveriş yapan müşterilerden geliyor.
3. **Gecikme memnuniyeti yıkıyor.** Geciken siparişlerde ortalama puan **4,29'dan 2,27'ye** düşüyor; olumsuz puan oranı ~7 kat artıyor.
4. **İki teslimat krizi:** Kasım 2017 (Black Friday) ve Şubat–Mart 2018. Mart 2018'de siparişlerin %19'u gecikti.
5. **Bölgesel fark:** İkinci büyük pazar RJ'de gecikme oranı SP'nin 2,7 katı ve büyüme ilk 10 eyalet içinde en düşük.

→ [Tüm bulgular](docs/bulgular.md)

## Öneriler

| Öncelik | Öneri | Hedef |
|---|---|---|
| Hızlı kazanım | Tahmini teslim tarihlerini bölgeye göre yeniden ayarla | Zamanında teslim %93 → %96 |
| Hızlı kazanım | Olumsuz puan veren müşteriye 48 saatte dönüş | Kaybedilen müşteriyi geri kazanmak |
| Büyük proje | 30/90/180 gün temas noktalı sadakat programı | Tekrar alım %2,1 → %5 |
| Büyük proje | RJ lojistik iyileştirme programı | RJ gecikme %12 → %7 |

→ [Tüm öneriler ve yol haritası](docs/oneriler.md) · [Süreç haritası (as-is / to-be)](docs/surec_haritasi.md)

---

## Yaklaşım

| Aşama | Ne yapıldı | Çıktı |
|---|---|---|
| 1. İş problemi | Belirsiz talebin alt sorulara, KPI'lara ve kapsama dönüştürülmesi | [problem_statement.md](docs/problem_statement.md) |
| 2. Veri keşfi | 6 sorguyla veri kalitesi kontrolü, bulgular ve gerekçeli kararlar | [01_veri_kesfi.sql](sql/01_veri_kesfi.sql) |
| 3. Temizleme | Kuralları uygulayan, ham veriye dokunmayan temiz view'ler | [02_temizleme.sql](sql/02_temizleme.sql) |
| 4. Analiz | 5 alt soru için SQL analizleri | [sql/03–07](sql/) |
| 5. Dashboard | SQL ile doğrulanmış ölçülerle Power BI paneli | [dashboard/](dashboard/) |
| 6. Öneriler | Süreç haritası ve etki/efor matrisine göre önceliklendirilmiş aksiyonlar | [docs/](docs/) |

## Veri Kalitesi ve Önemli Kararlar

| Konu | Bulgu | Karar |
|---|---|---|
| Müşteri kimliği | `customer_id` her siparişte yeniden oluşturuluyor | Müşteriler `customer_unique_id` ile sayıldı |
| Dönem | 2016 ve Eylül–Ekim 2018 seyrek | Analiz dönemi Ocak 2017 – Ağustos 2018 |
| Yorumlar | Bazı siparişlerin birden fazla yorumu var | Sipariş başına en son yorum kullanıldı (JOIN tekrarını önlemek için) |
| Tekrar alım | Tekrar edenlerin %30'u ikinci siparişi aynı gün vermiş | Aynı gün siparişler "geri dönüş" sayılmadı (%3,0 → %2,1) |
| Teslimat süresi | Uç değerler (210 güne kadar) ortalamayı yukarı çekiyor | Ortalamayla birlikte medyan raporlandı |

## Kullanılan Araçlar

- **SQL (PostgreSQL):** CTE, pencere fonksiyonları (`ROW_NUMBER`, `LAG`, kümülatif toplam), `PERCENTILE_CONT`, view'ler
- **Python:** pandas ve SQLAlchemy ile veri yükleme
- **Power BI:** Veri modeli, DAX ölçüleri, koşullu biçimlendirme
- **İş analizi:** Problem tanımı, KPI tasarımı, süreç haritalama (Mermaid), etki/efor önceliklendirmesi
- **Git & GitHub:** Versiyon kontrolü

## Proje Yapısı

```
├── data/          # Ham CSV'ler (Git'e dahil değil, aşağıya bakın)
├── notebooks/     # Veri yükleme scripti
├── sql/           # Keşif, temizleme ve analiz sorguları (01–07)
├── dashboard/     # Power BI dosyası, PDF ve PNG
└── docs/          # Problem tanımı, bulgular, süreç haritası, öneriler
```

## Projeyi Çalıştırma

1. [Kaggle'dan Olist verisini](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) indirip CSV'leri `data/` klasörüne koyun.
2. PostgreSQL'de `olist` adında bir veritabanı oluşturun.
3. Gerekli kütüphaneleri kurun ve veriyi yükleyin:
   ```
   pip install pandas sqlalchemy psycopg2-binary
   python notebooks/01_veri_yukleme.py
   ```
4. `sql/02_temizleme.sql` dosyasını çalıştırarak temiz view'leri oluşturun.
5. Analiz sorgularını (`sql/03`–`07`) çalıştırın veya `dashboard/olist_dashboard.pbix` dosyasını Power BI Desktop ile açın.

---

**Hazırlayan:** Selen Ünal · [LinkedIn](https://www.linkedin.com/in/selen-%C3%BCnal-82a428292/)
