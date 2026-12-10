# Derin Pekiştirmeli Öğrenme ile Tarım Drone'u Simülasyonu

## Proje Özeti
Bu proje, derin pekiştirmeli öğrenme (Deep Q-Network, DQN) kullanarak tarım alanında hastalıklı bitki tespiti yapan bir drone ajanı geliştirmeyi amaçlamaktadır. Drone, ızgara biçimindeki tarlayı dolaşarak hastalıklı bitkileri bulmayı, batarya durumunu yönetmeyi ve görev sonunda şarj istasyonuna dönmeyi öğrenir. Proje Google Colab ortamında çalışacak şekilde hazırlanmış, görseller ve modeller Google Drive üzerinden kullanılmıştır. Ortam, OpenAI Gym arayüzüne uygun özel bir sınıf (`TarimOrtami`), ajan ise PyTorch ile yazılmıştır.

## Ortam
- **Izgara boyutu:** 6x6 hücre
- **Hücre tipleri:** `0` boş hücre, `1` sağlıklı bitki, `2` hastalıklı bitki
- **Harita:** Her bölümde rastgele oluşturulur; 5 boş hücre ve 5 hastalıklı bitki, geri kalan hücreler sağlıklı bitkidir.
- **Başlangıç pozisyonu:** (0, 0), şarj istasyonu
- **Batarya:** Her harekette %2 azalır, şarj istasyonunda her şarj adımında %10 dolar.
- **Bölüm sonu:** Batarya bitmesi, görev tamamlandıktan sonra istasyona dönüş veya 200 adım sınırı
- **Hedef:** Tüm hastalıklı bitkileri tespit ettikten sonra şarj istasyonuna dönmek

### Gözlem
Ajan; drone konumu, ziyaret edilen hücreler (6x6), drone çevresindeki 3x3 yerel görünüm, batarya yüzdesi, son şarjdan beri geçen adım sayısı ve hastalıklı bitki tespit oranını gözlemler. Bu bileşenler normalize edilip birleştirilerek 50 boyutlu bir durum vektörüne dönüştürülür.

### Aksiyonlar

| Kod | Aksiyon |
|---|---|
| 0 | Yukarı git |
| 1 | Aşağı git |
| 2 | Sola git |
| 3 | Sağa git |
| 4 | Şarj istasyonunda şarj |

### Ödül Sistemi

| Olay | Ödül |
|---|---|
| Yeni hastalıklı bitki tespiti | +100 |
| Tüm hastalıklı bitkilerin bulunması (görev tamamlama) | +50 |
| Görev tamamlandıktan sonra şarj istasyonuna dönüş | +50 |
| Görev tamamlandıktan sonra istasyon dışındaki her adım (eve yaklaşma teşviki) | en az +2 |
| Yeni boş hücre ziyareti | +10 |
| Yeni sağlıklı bitki hücresi ziyareti | +5 |
| Ziyaret edilmiş hücreye tekrar gitme | -2 |
| İstasyonda şarj | max(5, şarj miktarı x 0,5) |
| İstasyon dışında şarj denemesi | -10 |
| Bataryanın bitmesi | -50 |

### Görselleştirme
Tarla (`tarla.png`), boş hücre (`bos.png`), hastalıklı bitki (`kirmizi.png`), şarj istasyonu (`sarj.png`) ve drone (`drone.png`) görselleri ızgara üzerinde birleştirilerek Matplotlib ile gösterilir. Başlıkta adım sayısı, batarya, bulunan hastalıklı bitki sayısı ve son şarjdan beri geçen adım yer alır.

## Yöntem

### Model: AdvancedDroneDQN
Tam bağlantılı bir Q-ağı:
- Girdi: 50 boyutlu durum vektörü
- Gizli katmanlar: 128 → 64 → 32 nöron, ReLU aktivasyon
- Çıktı: 5 aksiyonun Q-değerleri

### Eğitim Algoritması
- **Politika ağı ve hedef ağ:** Hedef ağ her 200 optimizasyon adımında politika ağından kopyalanır.
- **Deney tamponu (Replay Buffer):** 10.000 kapasite, 64'lük mini-yığınlar
- **Kayıp fonksiyonu:** MSELoss
- **Optimizasyon:** Adam (öğrenme oranı 0,001), StepLR (her 500 bölümde 0,9 ile çarpma), gradyan kırpma (norm 1,0)
- **İndirim faktörü (γ):** 0,95
- **Epsilon-greedy:** ε 1,0'dan başlar, her optimizasyon adımında 0,995 ile çarpılarak en az 0,01'e iner.

### Eğitim Süreci
- **Bölüm sayısı:** 1500
- **Bölüm başına en fazla adım:** 200
- **İzlenen istatistikler:** Son 100 bölümün ortalama ödülü, hastalıklı bitki tespit oranı, eğitim kaybı, epsilon ve öğrenme oranı (her 100 bölümde yazdırılır)
- **Model kaydı:** En iyi ortalama ödüle sahip model `en_iyi_drone_dqn.pth`, ara modeller her 500 bölümde ve son model `drone_dqn.pth` olarak Google Drive'daki `models/` klasörüne kaydedilir.
- **Grafikler:** Ortalama ödül, tespit oranı ve kayıp grafikleri `egitim_grafikleri.png` olarak kaydedilir ve görüntülenir.

### Test
Eğitim sonunda en iyi model yüklenir ve ε = 0,01 ile 3 test bölümü çalıştırılır. Her adımda aksiyon, ödül ve batarya yazdırılır; test sonunda ortalama tespit oranı ve ortalama toplam ödül raporlanır.

## Sonuçlar
Depoda eğitim çıktısı, kayıtlı model veya grafik bulunmamaktadır; bu nedenle sayısal bir sonuç raporlanmamıştır.

## Kurulum ve Çalıştırma
1. Gerekli kütüphaneleri kurun:
```bash
pip install torch numpy matplotlib opencv-python gym
```
2. `tarla.png`, `bos.png`, `kirmizi.png`, `drone.png` ve `sarj.png` görsellerini bir klasöre koyun. Bu görseller depoda yer almamaktadır.
3. `drone.py` içindeki görsel klasörü (`resim_klasoru`) ve model kayıt yollarını kendi Google Drive veya yerel dizininize göre düzenleyin. Yerel çalıştırmada `google.colab` içe aktarımı ve `drive.mount` satırı kaldırılmalıdır.
4. Betiği çalıştırın; eğitim başlar, ardından en iyi model ile test yapılır:
```bash
python drone.py
```

## Klasör Yapısı

```
├── drone.py     # Ortam, DQN modeli, deney tamponu, eğitim ve test kodu
└── README.md
```

## Kullanılan Teknolojiler
- Python
- PyTorch
- OpenAI Gym (özel ortam tanımı)
- NumPy
- OpenCV (görsel yükleme ve yeniden boyutlandırma)
- Matplotlib
- Google Colab
