[← Mind a hat projekt](../../) · 02 / 06 · Értékesítési automatizálás

# Asztali ajánlatkészítő

## Excel-árlistából elküldhető PDF

Az értékesítő Excelben kapja az árlistát. Az érdeklődő három tételre kér ajánlatot. Ha közben változik a mennyiség, könnyű elfelejteni átírni a végösszeget egy kézzel szerkesztett dokumentumban.

Az Electron-alapú asztali alkalmazás beolvassa a terméklistát, feldolgozza a kiválasztott tételeket, és egységes sablonból PDF-ajánlatot készít.

## Egy ajánlat két változata

| Mintatétel | Mennyiség | Egységár | Tételérték |
|---|---:|---:|---:|
| Kültéri lámpa | 3 db | 12 000 Ft | 36 000 Ft |
| Tartókonzol | 3 db | 2 000 Ft | 6 000 Ft |
| Vezérlő | 1 db | 18 000 Ft | 18 000 Ft |
| **Összesen** | | | **60 000 Ft** |

A vevő még egy lámpát kér a hozzá tartozó konzollal. Az új ajánlatban négy lámpa, négy konzol és továbbra is egy vezérlő szerepel. Az új összeg **74 000 Ft**.

## Mi marad az értékesítő kezében?

Ő dönt a termékekről és a mennyiségekről. A program összeállítja a dokumentumot és előkészíti a fájlnevet. Az értékesítő küldés előtt a kész PDF-ben ellenőrizheti az új darabszámokat és a 14 000 Ft-os különbséget.

[A webshop termékadatainak frissítése hasonló feladat](../rlb-woocommerce/)

---

*Szemléltető példa, mintaadatokkal.*

[Kapcsolat](https://gbsystems.hu/#kapcsolat) · [RLB és WooCommerce →](../rlb-woocommerce/)
