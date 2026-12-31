[← Mind a hat projekt](../../) · 03 / 06 · Webáruházi integráció

# RLB és WooCommerce

## Készletfrissítés cikkszám alapján

A számlázóban már csak három darab van egy termékből, a webáruház még nyolcat mutat. A két rendszer összekötéséhez az RLB-ből exportált CSV-fájl szolgál adatforrásként.

A WooCommerce-importáló a cikkszám alapján kapcsolja össze a sorokat a termékekkel. Így két hasonló nevű, eltérő méretű termék készlete külön kezelhető.

## Mit kell látni az import után?

| Cikkszám | Mintatermék | Webshop előtte | RLB-export | Elvárt készlet |
|---|---|---:|---:|---:|
| SZ-010 | Szűrő, 10 mm | 8 | 3 | **3** |
| SZ-012 | Szűrő, 12 mm | 8 | 8 | 8 |
| CS-020 | Csatlakozó | 4 | 4 | 4 |
| TO-005 | Tömítés | 12 | 12 | 12 |
| FE-001 | Fedél | 2 | 2 | 2 |

Az öt termék közül csak az **SZ-010** készlete változik. A 12 mm-es szűrőnél továbbra is nyolc darabnak kell maradnia.

## Amire az összekötésnél figyelni kell

A CSV pillanatfelvétel. Ha az export után új rendelés érkezik, annak hatása még hiányozhat a fájlból. Ezért a bevezetéskor tisztázni kell, mikor készül az export, és melyik rendszerben könyvelik a rendelést.

[Mikor érdemes fájl helyett API-t használni?](https://gbsystems.hu/api-integracio/)

---

*Szemléltető példa, mintaadatokkal.*

[Kapcsolat](https://gbsystems.hu/#kapcsolat) · [Műhely →](../muhely/)
