# 🔍 Vaka Analizleri: Mutasyon İncelemesi (Case Studies)

Bu sayfa, üretilen testler arasından seçilen kritik örneklerin teknik derinlemesine analizini içerir.

## Vaka #1: Store Buffering (SB) Mutasyonu
**Dosya Adı:** `mutant_0333_SB004.litmus`  
**Analiz Sonucu:** `Undef: Yes` (Hatalı/Data Race)

### 💻 Litmus Kod Yapısı
```c
P0 (volatile int* y, volatile int* x) {
  *x = 1;      // X değişkenine yazma
  int r0 = *y; // Y değişkeninden okuma
}

P1 (volatile int* y, volatile int* x) {
  *y = 1;      // Y değişkenine yazma
  int r0 = *x; // X değişkeninden okuma
}

exists (0:r0=0 /\ 1:r0=0)