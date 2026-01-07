# Uzay Simülasyonu (Space Simulation)

Bu proje, **Bursa Teknik Üniversitesi Bilgisayar Mühendisliği** Bölümü, **Algoritmalar ve Programlama** dersi dönem projesi kapsamında geliştirilmiştir.

Uygulama, bir bilim insanının (kullanıcının) Güneş Sistemi'ndeki farklı gezegenlerde temel fizik deneylerini simüle etmesini sağlayan konsol tabanlı bir C kodudur.

## Proje Hakkında

Program, kullanıcıdan adını isteyerek başlar ve ardından seçilen fizik deneylerini simüle eder. Girilen değerler (kütle, hız, süre vb.) kullanılarak, Güneş Sistemi'ndeki 8 gezegenin (Merkür, Venüs, Dünya, Mars, Jüpiter, Satürn, Uranüs, Neptün) yerçekimi ivmelerine göre cevaplar döndürülür.

### Teknik Özellikler ve Gereksinimler

Bu proje, ders kapsamında belirtilen aşağıdaki teknik kurallara tam uyum sağlar:

* **Pointer Aritmetiği:** Dizilere (gezegen isimleri ve yerçekimi ivmeleri) erişim, klasik indisleme (`dizi\[i]`) yerine pointer aritmetiği (`\*(dizi+i)`) ile yapılmıştır.
* **Ternary Operator:** Kullanıcıdan alınan negatif değerler (süre, kütle, uzunluk vb.), `if-else` blokları yerine ternary operatörü (`(x<0)?-x:x`) kullanılarak mutlak değere çevrilmiştir.
* **Modüler Yapı:** Her deney ayrı bir fonksiyon olarak tasarlanmış ve ana menüden yönetilmektedir.

## Deney Listesi

Simülasyon kapsamında aşağıdaki 9 fizik deneyi gerçekleştirilebilmektedir:

1. **Serbest Düşme Deneyi:** Belirli bir sürede düşülen mesafeyi hesaplar.
2. **Yukarı Atış Deneyi:** Fırlatılan cismin çıkabileceği maksimum yüksekliği hesaplar.
3. **Ağırlık Deneyi:** Bir kütlenin farklı gezegenlerdeki ağırlığını hesaplar.
4. **Kütleçekimsel Potansiyel Enerji Deneyi:** Cismin potansiyel enerjisini hesaplar.
5. **Hidrostatik Basınç Deneyi:** Sıvı basıncını hesaplar.
6. **Arşimet Kaldırma Kuvveti Deneyi:** Sıvı içindeki cisme etkiyen kaldırma kuvvetini hesaplar.
7. **Basit Sarkaç Periyodu Deneyi:** Sarkacın salınım periyodunu hesaplar.
8. **Sabit İp Gerilmesi Deneyi:** Asılı duran cismin ipte oluşturduğu gerilmeyi hesaplar.
9. **Asansör Deneyi:** İvmelenen bir asansör içindeki cismin etkin ağırlığını hesaplar (Tavana yapışma/Sıfır ağırlık durumu kontrolü dahildir).

## Kurulum ve Çalıştırma

Projeyi kendi bilgisayarınızda derleyip çalıştırmak için bir C derleyicisi dışında bir şeye ihtiyacınız yoktur.

1. projeyi indirin.
2. çalıştırın.

## Hazırlayan

* **Ad Soyad:** Yahya Bilal BOLAT
* **Öğrenci No:** 25360859002
* **Bölüm:** Bilgisayar Mühendisliği
* **Ders:** Algoritmalar ve Programlama

