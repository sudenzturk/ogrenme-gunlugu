# Onluk Sayıyı İkilik Sayıya Çevirme

## Nerede karşılaştım?
Bilgisayar Mühendisliğine Giriş dersinde sayı sistemleri konusu işlenirken bilgisayarın verileri neden 0 ve 1 ile sakladığını öğrendik. Derste verilen alıştırmalarda onluk sayıları ikilik sayıya çevirmemiz istendi.

## Ne öğrendim?
İkilik sistemde yalnızca 0 ve 1 rakamları kullanılır ve her basamak 2'nin bir kuvvetini gösterir. Onluk bir sayıyı ikiliğe çevirmek için sayı bölüm 0 olana kadar sürekli 2'ye bölünür. Her adımda kalan yazılır ve kalanlar sondan başa doğru okunduğunda ikilik karşılık elde edilir. Sonucu kontrol etmek için basamak değerleri toplanarak tekrar onluğa çevrilebilir.

## Örnek
```
13'ü ikiliğe çevirme:
13 / 2 = 6  kalan 1
 6 / 2 = 3  kalan 0
 3 / 2 = 1  kalan 1
 1 / 2 = 0  kalan 1
Kalanlar sondan başa okunur: 13 = 1101 (ikilik)

Kontrol: 1x8 + 1x4 + 0x2 + 1x1 = 8 + 4 + 0 + 1 = 13
```

## Kaynak
[İkili sayı sistemi - Vikipedi](https://tr.wikipedia.org/wiki/%C4%B0kili_say%C4%B1_sistemi)
