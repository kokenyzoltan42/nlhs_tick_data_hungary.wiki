Ez a dokumentáció nem tartalmazza a teljes elméleti hátteret. Célja (egyelőre) az, hogy a [Hálózat készítés és elemzése](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/Hálózat-készítés-és-elemzés) című Wiki oldalon található implementációs leírást érthetőbbé tegye.

[Eredeti cikk](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1002687#s2)

# SparCC algoritmus lépései

## Főbb lépések

1. Újrageneráljuk az adatokat Dirichlet-eloszlás szerint ((az eredeti $x_i$ vektorokból $w_i$ vektorok lesznek))
2. Kiszámoljuk a log-ratio-k varianciáját: $t_{ij} = \mathrm{Var}\left[\log{\space \frac{w_i}{w_j}}\right]$, ahol $w_i$ és $w_j$ az i-edik és j-edik baktériumhoz tartozó vektor. Így kapjuk meg a $T$ mátrixot
3. Becsüljük a szórásokat ($\Omega$ mátrix). Ennek kiszámolásához a következő "egyenletet" oldjuk meg:

$$\sum_{j=1}^D t_{ij} \approx (D-1)\cdot \omega_{i}^2 + \sum_{j \neq i}^{D} \omega_{j}^2, \space \space \space i = 1, 2, \dots, D$$

ahol $\omega_i = \mathrm{Var}\left[\log{\space w_i}\right]$

4. A szórások meghatározása után már vissza tudunk helyettesíteni a következő egyenletbe (Mivel ismerjük a $T$, illetve $\Omega$ mátrixokat):

$$\rho_{ij} = \dfrac{\omega_i^2 + \omega_j^2 - t_{ij}}{2 \cdot \omega_i \cdot \omega_j}$$

5. Végül egy iterációt alkalmazunk:
    1. Azonosítjuk a legerősebben korreláló, korábban nem kizárt párt (az, hogy mi számít erősen korrelálónak függ az algoritmus paramétereitől) és hozzáadjuk a "kizárt párok listájához".
    2. Azonosítjuk azokat a komponenseket, amik kizárólag kizárt párokból állnak és kihagyjuk őket az elemzésből. Amennyiben 3 kivételével minden komponenst ki kellett hagyni az elemzésből, akkor leáll az algoritmus (nem teljesültek a feltételek)
    3. Amennyiben szükség volt komponensek eltávolítására, újra kell számolni a $T$ mátrixot, majd a korrelációkat.
    4. Újra iterációt alkalmazunk az i.-től iii-ig, addig amíg el nem érjük a kívánt iteráció mennyiséget (`x_iter`), vagy amíg már nem találunk erősen korreláló párokat.

Az eddigi lépéseket (1-től 5-ig) `n_iter` alkalommal végezzük el és minden iterációnál letároljuk a korrelációkat. Végül a korrelációmátrixok mediánjával tér vissza az algoritmus.

## Javaslatok az algoritmus egy-egy lépésének megvalósításához

Az általánosság megszorítása nélkül tételezzük fel, hogy kezdetben az adatmátrixunk egy $50 \times 200$-as. Ami azt jelenti, hogy $50$ db baktérium (OTU) adatait vizsgáljuk $200$ db mintán ([Példa](https://github.com/dlegor/SparCC/blob/master/example/fake_data.txt)).

### 1. lépés

Az adatok Dirichlet-eloszlás szerinti újragenerálása kapcsán érdemes még annyit megemlíteni, hogyan kezeljük le a nullákat (ez ugye egy zavaró tényező a log-transzformációnál). Erre sokféle módszer van, de mi azt a megoldást alkalmazzuk, hogy az adatmátrix minden eleméhez hozzáadunk $1$-et.

### 2. lépés

A $t_ij$ értékek meghatározása kétféleképpen is elvégezhető:
- Komponensenként végezzük el az osztásokat
- Vegyük észre, hogy $t_{ij} = \mathrm{Var}\left[\log{\frac{w_i}{w_j}}\right] = \mathrm{Var}\left[\log{w_i} - \log{w_j}\right]$.

A legjobb (és leggyorsabb) megoldás python-ban az első verzió alkalmazása. (Az így kapott $T$ mátrix $50 \times 50$-es lesz)

### 3. lépés

A fent említett egyenletből a következőképpen kapható meg az $\Omega$ mátrix:

Először definiáljuk az $50 \times 50$-es $M$ mátrixot, aminek főátlójában $50 - 1 = 49$-ek szerepelnek, a többi helyen pedig $1$-esek. Az $\Omega$ mátrixot a következőképpen számolhatjuk ki:

$$\Omega = M^{-1} \cdot \sum_{j=1}^{50} t_{ij}$$

Az így kapott $\Omega$ mátrix is $50 \times 50$-es lesz. Arról, hogy miért érdemes így kiszámolni az $\Omega$ mátrixot az [5. lépésnél](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#5-lépés) olvashatunk.

### 4. lépés

Bár ez a lépés nem igényelne különösebb magyarázatot, de annyit még érdemes megemlíteni, hogy a numerikus pontosság érdekében érdemes először kiszámolni a számlálót és azt beszorozni $0.5$-el, majd ezt az eredményt leosztani $\omega_i$-vel és végül az így kapott eredményt leosztani $\omega_j$-vel.

### 5. lépés

Az első szekcióban leírt lépéssorozat elég részletes, ezért itt csak a [3. lépésben](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#3-lépés) említett $M$ mátrixról lesz szó.

Az $M$ mátrix efféle meghatározása kényelmes számunkra, mivel ha ki kell zárnunk egy-egy párt, akkor azt ezen mátrixon keresztül tehetjük meg. Ha a legerősebb korreláció a 2. és 5. baktérium között van, akkor kivonunk egyet $m_{2,5}$, $m_{5,2}$, $m_{2,2}$, $m_{5,5}$-ből.

Ha egy komponenst (baktériumot) ki kell zárnunk az elemzésből, akkor a $T$ mátrix esetén lenullázuk az ahhoz a komponenshez tartozó sort, oszlopot. Az $M$ mátrix esetén hasonlóan járunk el annyi különbséggel, hogy a főátlóban meg kell hagynunk egy $1$-est.

Az így kapott $M$ és $T$ mátrixok segítségével újra kiszámoljuk a korrelációt és a kizárt baktérium sorát és oszlopát `NaN` értékekkel helyettesítjük (a korrelációkat tartalmazó mátrixban).

(Ezt a lépést pedig ugyebár addig ismételgetjük (mindig az előző iterációból kapott korrelációkkal és $M$ mátrixszal), amíg találunk "túlerősen korreláló" párokat, vagy amíg az iteráció tart)


