# Sipariş Süreci Haritası

## 1. Mevcut Süreç (As-Is)

```mermaid
flowchart LR
    A([Müşteri sipariş verir]) --> B[Ödeme onaylanır]
    B --> C[Satıcı faturalar ve hazırlar]
    C --> D[Kargoya verilir]
    D --> E[Müşteriye teslim edilir]
    E --> F[Memnuniyet anketi gönderilir]
    F --> G([Müşteri puan verir])
    G --> H((Süreç biter))

    A -.-> T[/"Tahmini teslim tarihi<br/>müşteriye gösterilir"/]

    T:::sorun
    D:::sorun
    H:::sorun

    classDef sorun fill:#fde2e2,stroke:#d9534f,color:#000
```

### Sorun noktaları

| # | Süreç adımı | Sorun | Kanıt |
|---|---|---|---|
| 1 | Tahmini teslim tarihi | Verilen söz tutulamıyor. Mart 2018'de medyan teslimat yalnızca 2–3 gün uzarken gecikme oranı 4 katına çıktı. | Gecikme oranı Mart 2018'de %19,0 |
| 2 | Kargo ve teslimat | Bölgesel performans farkı çok büyük. RJ'de gecikme SP'nin 2,7 katı. | RJ %12,1, SP %4,5 gecikme |
| 3 | Süreç sonu | Teslimat ve puanlamadan sonra müşteriyle hiçbir temas yok. Müşteriyi geri getirecek bir adım bulunmuyor. | Gerçek tekrar alım oranı %2,1 |

## 2. Önerilen Süreç (To-Be)

```mermaid
flowchart LR
    A([Müşteri sipariş verir]) --> B[Ödeme onaylanır]
    B --> C[Satıcı faturalar ve hazırlar]
    C --> D[Kargoya verilir]
    D --> X{Gecikme riski var mı?}
    X -- Evet --> N[Müşteriye proaktif<br/>bilgilendirme]
    N --> E
    X -- Hayır --> E[Müşteriye teslim edilir]
    E --> F[Memnuniyet anketi gönderilir]
    F --> G{Puan?}
    G -- 1-2 puan --> R[Müşteri hizmetleri<br/>48 saat içinde iletişim]
    G -- 4-5 puan --> S[Teşekkür + ikinci alışveriş<br/>teşviki]
    R --> L
    S --> L[Sadakat döngüsü:<br/>30, 90 ve 180. gün hatırlatmaları]
    L --> A

    A -.-> T[/"Bölgeye göre kalibre edilmiş<br/>tahmini teslim tarihi"/]

    T:::yeni
    X:::yeni
    N:::yeni
    R:::yeni
    S:::yeni
    L:::yeni

    classDef yeni fill:#e2f4e2,stroke:#5cb85c,color:#000
```

### Değişiklikler

| Yeni adım | Hangi sorunu çözüyor |
|---|---|
| Bölgeye göre kalibre edilmiş tahmini tarih | Sorun 1: Gerçekçi söz vererek beklenti ile gerçek arasındaki farkı kapatmak |
| Gecikme riski kontrolü ve proaktif bilgilendirme | Sorun 1 ve 2: Gecikme kaçınılmazsa müşteriyi önceden bilgilendirmek |
| Olumsuz puana 48 saat içinde dönüş | Sorun 3: Kötü deneyim yaşayan müşteriyi kaybetmemek |
| Sadakat döngüsü | Sorun 3: Süreci tek seferlik bir işlemden tekrar eden bir ilişkiye çevirmek |

**Temel fark:** Mevcut süreç düz bir çizgi, teslimatla bitiyor. Önerilen süreç bir **döngü**, müşteriyi tekrar başa getiriyor.