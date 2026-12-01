# Algoritma

## Algoritma Deskriptif Memindahkan Kopi dan Teh

1. Mulai
2. Siapkan Teh di gelas A
3. Siapkan Kopi di gelas B
4. Siapkan gelas C
5. Tuangkan kopi di gelas B ke gelas C
6. Tuangkan Teh di gelas A ke gelas B
7. Tuangkan kopi di gelas C ke gelas A
8. Selesai 

## Algoritma Menentukan Bilangan Ganjil dan Genap

### Deskriptif 

1. Mulai
2. Tentukan angka (x) yang ingin dicek
3. Lakukan pembagian angka (x) tersebut dengan angka 2
4. Simpan hasilnya (y)
5. Jika hasil pembagian (y) merupakan bilangan bulat, maka angka (x) tersebut adalah **bilangan genap**
6. Jika hasil pembagian (y) merupakan bilangan pecahan atau desimal, maka angka (x) tersebut adalah **bilangan ganjil**
7. Selesai


### Flowchart

```mermaid

  flowchart LR
      Start@{ shape: circle, label: Start}
      Input1@{ shape: lean-r, label: Masukkan nomor x}
      Proses1@{ shape: rectangle, label: y = x % 2}
      Cabang1@{ shape: diamond, label: y == 0}
      Hasil1@{ shape: rectangle, label: Genap}
      Hasil2@{ shape: rectangle, label: Ganjil}
      Stop@{ shape: dbl-circ, label: "Stop" }

      Start ---> Input1
      Input1 ---> Proses1
      Proses1 ---> Cabang1
      Cabang1 -- true --> Hasil1
      Cabang1 -- false --> Hasil2
      Hasil1 ---> Stop
      Hasil2 ---> Stop

```

## Algoritma Menghitung Luas dan Keliling Lingkaran

1. Mulai
2. Masukkan nilai jari-jari lingkaran
3. Jika nilai jari-jari habis dibagi angka 7, gunakan nilai pi sebesar 22/7
4. Selain itu, gunakan nilai pi sebesar 3.14
5. Kuadratkan nilai jari-jari, lalu kalikan dengan nilai pi
6. Tampilkan hasilnya sebagai **Luas Lingkaran**
7. Kalikan nilai jari-jari dengan angka 2, lalu kalikan dengan nilai pi
8. Tampilkan hasilnya sebagai **Keliling Lingkaran**
9. Selesai
