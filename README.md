Bu ödevde TypeScript dilinde 20 tane soru vardı.
Soruların çoğu tiplerle (generic, mapped type, infer falan) alakalıydı.
Bazılarını yaparken baya uğraştırdı, özellikle 13 ve 20. sorularda biraz zorlandım ama sonunda hepsi çalıştı diyebilirim.
Bazı hataları da bilerek bıraktım çünkü hocanın beklediği şey “@ts-expect-error” uyarısının çıkmasıydı.
Hepsini ayrı dosyalarda yazdım (Soru1.ts, Soru2.ts, … Soru20.ts) ve terminalden npx ts-node ile çalıştırdım.
TypeScript’te infer, mapped type ve conditional type konularını ilk defa bu kadar derinlemesine gördüm.
Özellikle infer kısmı beni biraz zorladı ama birkaç örnekle çözmeyi başardım.
Bazı sorularda hoca “derleyicide hata olması gerekiyor” dediği için, o satırları bilerek silmedim.

Soru	             Açıklama
1	Basit generic fonksiyon tanımı
2	Interface yapısında generic örnek
3	Basit hafıza yapısı oluşturuldu
4	Objelerde opsiyonel alan örneği
5	Objelerin değiştirilemez alanları
6	Partial ve Readonly kombinasyonu
7	Soyut sınıf kullanımı
8	Statik özellik ve metod örneği
9	Tip kontrolü örneği
10	Fonksiyon dönüş tipi
11	Promise içinden tip çıkarma
12	Fonksiyon tipi örneği
13	Mapped type uygulaması
14	Sadece string değer kabul eden tip
15	İç içe readonly yapısı
16	Farklı ID türleri oluşturma
17	Union tipten filtreleme
18	Fonksiyonun son parametresi
19	Dizi eleman tipini alma
20	Rota parametrelerini ayrıştırma

