# SparCC leírása

Ez a leírás nem teljesértékű, nem tartalmazza a teljes elméleti hátteret (jelenleg). A leírás célja, hogy megmagyarázza a [SparCC algoritmus lépései] című szekció egy-egy lépését (pl. Hogyan határozzuk a szórásokat).

# SparCC algoritmus lépései

1. Újrageneráljuk az adatokat Dirichlet-eloszlás szerint (az eredeti $x_i$ vektorokból $w_i$ vektorok lesznek)
2. Kiszámoljuk a log-ratio-k varianciáját: $t_{ij} = \mathrm{Var}\left[\log{\frac{w_i}{w_j}}\right]$, ahol $w_i$ és $w_j$ az i-edik és j-edik baktériumhoz tartozó vektor. Így kapjuk meg a $T$ mátrixot
3. Becsüljük a szórásokat ($\Omega$ mátrix). Ennek kiszámolásához a következő "egyenletet" oldjuk meg:

 $$\sum_{j=1}^D t_{ij} \approx (D-1)\cdot \omega_{i}^2 + \sum_{j \neq i}^{D} \omega_{j}^2, \space \space \space i = 1, 2, ..., D$$

4. A szórások meghatározása után már vissza tudunk helyettesíteni a következő egyenletbe (Mivel ismerjük a $T$, illetve $\Omega$ mátrixokat):

$$\rho_{ij} = \dfrac{\omega_i^2 + \omega_j^2 - t_{ij}}{2 \cdot \omega_i \cdot \omega_j}$$

5. Végül egy iterációt alkalmazunk:
    1. Azonosítjuk az erősen korreláló, korábban nem kizárt párokat (az, hogy mi számít erősen korrelálónak függ az algoritmus paramétereitől) és hozzáadjuk a "kizárt párok listájához".
    2. Azonosítjuk azokat a komponenseket, amik kizárólag kizárt párokból állnak és kihagyjuk őket az elemzésből. Amennyiben 3 kivételével minden komponenst ki kellett hagyni az elemzésből, akkor leáll az algoritmus (nem teljesültek a feltételek)
    3. Amennyiben szükség volt komponensek eltávolítására, újra kell számolni a $T$ mátrixot, majd a korrelációkat.
    4. Újra iterációt alkalmazunk az i.-től iii-ig, addig amíg el nem érjük a kívánt iterációt (`n_iter`?), vagy amíg már nem találunk erősen korreláló párokat.

Az eddigi lépéseket (1-től 5-ig) `x_iter` alkalommal végezzük el és minden iterációnál letároljuk a korrelációkat. Végül a korrelációk mediánjával tér vissza az algoritmus.
