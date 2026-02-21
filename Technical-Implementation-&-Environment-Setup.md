Bu sayfa, projenin geliştirme ortamının nasıl kurulduğunu ve test süreçlerini detaylandırmaktadır.

1.  ### Environment Requirements
Geliştirme ortamı WSL2 (Ubuntu) üzerinde yapılandırılmış ve aşağıdaki araçlar kullanılmıştır:

* OCaml & Opam: herdtools7 paketinin yönetimi için.

* Herdtools7: herd7 (simülatör) ve diy7 (test üretici) araçlarını içerir.

* Python 3 & Pandas: Test mutasyonları ve veri analizi için.

* Graphviz: Bellek grafikleri ve .dot dosyalarının görselleştirilmesi için.

2. ### Installation Steps
Sistem kurulumu için terminalde izlenen adımlar:
* >  `sudo apt update && sudo apt upgrade -y`
* >  `sudo apt install -y gcc make m4 ocaml-interp opam git graphviz python3-pip`
* >  `opam init --disable-sandboxing`
* >  `eval $(opam env)`
* >  `opam install herdtools7 -y`

3. ### Test Generation & Mutation Workflow
* Projede standart diy7 komutlarının kısıtlı kalması nedeniyle Custom Mutation yöntemine geçilmiştir.

* Initial Trials: diy7 -arch X86 -relax PodWR... komutları ile denemeler yapıldı.

* Mutation Script (mutate_tests.py): Mevcut .litmus dosyaları üzerinde bariyer değişimi ve NOP enjeksiyonu yapan Python scripti geliştirildi.

* Visual Analysis: Testlerin bellek grafiklerini incelemek için şu komut kullanıldı:
* `herd7 -show graph -o output.dot test.litmus && dot -Tpng output.dot -o output.png`
4. ### Data Analysis & Results
* Üretilen 1000 testin analizi için analyze_tests.py kullanılarak sonuçlar analiz_sonuclari.csv dosyasına aktarılmıştır. İstatistiksel özet için:
`import pandas as pd`
`df = pd.read_csv('analiz_sonuclari.csv')`
`print(df['Observation'].value_counts())`
