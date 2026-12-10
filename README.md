# Algoritma

## Algoritma Deskriptif Memindahkan Kopi dan Teh

### Deskirptif

1. Mulai
2. Siapkan gelas berisi Teh
3. Siapkan gelas berisi Kopi
4. Siapkan gelas kosong sebagai penyimpanan sementara
5. Tuangkan kopi ke gelas yang kosong
6. Tuangkan Teh ke gelas yang sebelumnya berisi Kopi
7. Tuangkan Kopi ke gelas yang sebelumnya berisi Teh
8. Selesai

### Flowchart

```mermaid

flowchart LR
  Start@{shape: circle, label: Start}
  Proses1@{shape: rect, label: glassOfTea = "tea"}
  Proses2@{shape: rect, label: glassOfCoffee = "coffee"}
  Proses3@{shape: rect, label: emptyGlass = ""}
  Proses4@{shape: rect, label: emptyGlass = glassOfCoffee}
  Proses5@{shape: rect, label: glassOfCoffee = glassOfTea}
  Proses6@{shape: rect, label: glassOfTea = emptyGlass}
  Stop@{shape: dbl-circ, Stop}

  Start ---> Proses1
  Proses1 ---> Proses2
  Proses2 ---> Proses3
  Proses3 ---> Proses4
  Proses4 ---> Proses5
  Proses5 ---> Proses6
  Proses6 ---> Stop

```

### Pseudocode

```

DECLARE glassOfTea : STRING
DECLARE glassOfCoffee : STRING
DECLARE emptyGlass : STRING

glassOfTea <- "tea"
glassOfCoffee <- "coffee"

emptyGlass <- glassOfCoffee
glassOfCoffee <- glassOfTea
glassOfTea <- emptyGlass

```

## Algoritma Menentukan Bilangan Ganjil dan Genap

### Deskriptif

1. Mulai
2. Masukkan angka yang ingin dicek
3. Lakukan modulo untuk angka tersebut
4. Jika hasil modulo merupakan nol, tampilkan **bilangan genap**
5. Jika hasil modulo merupakan satu, tampilkan **bilangan ganjil**
6. Selesai

### Flowchart

```mermaid

flowchart LR
  Start@{ shape: circle, label: Start}
  Input1@{ shape: lean-r, label: x}
  Proses1@{ shape: rectangle, label: y = x % 2}
  Cabang1@{ shape: diamond, label: y == 0}
  Hasil1@{ shape: lean-r, label: Even}
  Hasil2@{ shape: lean-r, label: Odd}
  Stop@{ shape: dbl-circ, label: "Stop" }

  Start ---> Input1
  Input1 ---> Proses1
  Proses1 ---> Cabang1
  Cabang1 -- true --> Hasil1
  Cabang1 -- false --> Hasil2
  Hasil1 ---> Stop
  Hasil2 ---> Stop

```

### Pseudocode

```

DECLARE x : INTEGER
DECLARE y : INTEGER

INPUT x
y <- x MOD 2

IF y = 0 THEN
  OUTPUT "Even"
ELSE
  OUTPUT "Odd"
ENDIF

```

## Algoritma Menghitung Luas dan Keliling Lingkaran

### Deskriptif

1. Mulai
2. Masukkan nilai jari-jari lingkaran
3. Jika nilai jari-jari habis dibagi angka 7, gunakan nilai pi sebesar 22/7
4. Selain itu, gunakan nilai pi sebesar 3.14
5. Kuadratkan nilai jari-jari, lalu kalikan dengan nilai pi
6. Tampilkan hasilnya sebagai **Luas Lingkaran**
7. Kalikan nilai jari-jari dengan angka 2, lalu kalikan dengan nilai pi
8. Tampilkan hasilnya sebagai **Keliling Lingkaran**
9. Selesai

### Flowchart

```mermaid

flowchart TB
  Start@{ shape: circle, label: Start}
  Input1@{ shape: lean-r, label: radius}
  Proses1@{ shape: rect, label: y = radius % 7}
  Cabang1@{ shape: diamond, label: y == 0}
  Proses2@{ shape: rect, label: pi = 22/7}
  Proses3@{ shape: rect, label: pi = 3.14}
  Proses4@{ shape: rect, label: Area = pi * radius * radius}
  Proses5@{ shape: rect, label: Circumference = pi * radius * 2}
  Hasil3@{ shape: lean-r, label: Area}
  Hasil4@{ shape: lean-r, label: Circumference}
  Stop@{ shape: dbl-circ, label: "Stop" }

  Start ---> Input1
  Input1 ---> Proses1
  Proses1 ---> Cabang1
  Cabang1 -- true --> Proses2
  Cabang1 -- false --> Proses3
  Proses2 ---> Proses4
  Proses3 ---> Proses4
  Proses4 ---> Proses5
  Proses5 ---> Hasil3
  Hasil3 ---> Hasil4
  Hasil4 ---> Stop
```

### Pseudocode

```

DECLARE radius : INTEGER
DECLARE y : INTEGER
DECLARE pi : REAL
DECLARE Area : REAL
DECLARE Circumference : REAL

INPUT radius
y <- radius MOD 7

IF y = 0 THEN
  pi <- 22/7
ELSE
  pi <- 3.14
ENDIF

Area <- pi * r * r
Circumference <- pi * r * 2

OUTPUT Area
OUTPUT Circumference
```
