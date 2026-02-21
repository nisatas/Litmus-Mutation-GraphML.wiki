# 📈 Veri Seti İstatistikleri (Dataset Overview)

Bu sayfa, üretilen 1052 adet mutasyon testinin `herd7` analizi sonucunda ortaya çıkan dağılımını özetlemektedir.

### 📊 Etiket Dağılımı (Label Distribution)

Üretilen mutantların AI eğitimi için "Ground Truth" (Kesin Doğru) etiketleri şu şekildedir:

| Etiket (Undef) | Test Sayısı | Yüzde (%) | Durum Açıklaması |
| :--- | :---: | :---: | :--- |
| **Yes (Unsafe)** | 552 | ~52.5% | Data Race / Belirsiz Davranış Yakalandı |
| **No (Safe)** | 500 | ~47.5% | Güvenli / Stabil Çalışma |
| **Toplam** | **1052** | **100%** | |

### 💡 Veri Bilimi Analizi
Veri setinin yaklaşık **%50-%50** oranında dengelenmiş olması (Balanced Dataset), eğitilecek AI modelinin yanlılık (bias) geliştirmesini engeller. Model, hem güvenli kod yapılarını hem de hatalı (data race içeren) yapıları eşit ağırlıkta öğrenerek daha yüksek tahmin başarısı sergileyecektir.

---
*İstatistikler `python3 analyze_tests.py` komutu çıktılarından elde edilmiştir.*
