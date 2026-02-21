Bu proje, x86 ve ARM mimarileri üzerindeki bellek modellerini test etmek amacıyla diy7 araç seti kullanılarak üretilen mutasyon testlerinin analizine odaklanmaktadır. Temel amacımız, bariyer manipülasyonları ve alakasız komut (NOP) enjeksiyonları ile AI modellerinin değişken isimlerine değil, gerçek kod mantığına odaklanmasını sağlamaktır.

###  Core Concepts (Technical Discussion Notes)

* Non-Atomic Data Race: "Undefined behavior" durumudur. Sistemin beklenmedik (99999 gibi rastgele) veriler üretmesine neden olabilir. Öncelikli hedefimiz bu yarış durumlarını tespit etmektir.

* Atomic Data Race: Relaxed atomic operasyonları, senkronizasyon için kullanıldığında bellek modelleri tarafından doğrudan "data race" olarak kabul edilmeyebilir. Ancak yine de bir "race" problemidir (yazma sırası belirsizliği).

* Memory Barriers: Testlerde acq_rel bariyerleri relaxed ile değiştirilerek mutasyonlar oluşturulmuştur.
### Test Generation Strategy
diy7 varsayılan parametrelerle (dar arama nedeniyle) bazen 0 sonuç ürettiği için stratejimizi Base Test Mutation olarak güncelledik.

### 1. Mutation Methodology
* Barrier Manipulation: acquire/release bariyerleri relaxed ile değiştirilerek zayıflatıldı.

* NOP Injection: AI'ın değişken isimlerine aşırı duyarlılık (overfitting) göstermesini engellemek için kod arasına alakasız nop komutları eklendi.

* Variable Randomization: Değişken isimleri (x, y, r1) randomize edilerek modelin sadece yapısal analize odaklanması sağlandı.
### 🧪 Test Sets & Generation Results

Aşağıdaki tablo, projenin başlangıcında `diy7` ile yapılan ilk denemeleri ve ardından strateji değişikliği ile üretilen mutasyon setlerini özetlemektedir:

| Architecture | Generator Command / Method | Status / Result |
| :--- | :--- | :--- |
| **x86** | `diy7 -arch X86 -name X1000 -relax PodWR,PodRW,PodRR,PodWW -mix true -size 6 -nprocs 4` | ⚠️ 0 Tests Produced (Too narrow search) |
| **ARM (AArch64)** | `diy7 -arch AArch64 -name ARM1000 -relax Pod** -mix true -size 3 -nprocs 2` | ⚠️ 0 Tests Produced |
| **Custom Mutation** | **Base test manipulation (Barrier relaxation & NOP injection)** | ✅ **1000+ Mutant Tests Generated** |

**Not:** `diy7` komutları çok dar bir arama yaptığı için manuel mutasyon yöntemine geçilmiştir. Bu yöntemde `acq_rel` bariyerleri `relaxed` ile değiştirilmiş ve AI'ın değişken isimlerine takılmaması için kod aralarına `nop` komutları serpiştirilmiştir.