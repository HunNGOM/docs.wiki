# Alapkoncenpció

Fontos, hogy a tagok adatait csak az arra jogosultak láthassák és kezelhessék.

## Azonosítás

A felhasználók kezelésére javasoljuk az Azure Active Directory B2C rendszerének használatát, amelybe bárki be tud lépni, aki egy ismert szolgáltatónál felhasználóval rendelkezik. Ezzel a felhasználók azonosítását (authentikáció) megoldottnak tekintjük.

## Jogosultságkezelés

A felhasználók jogosultságkezelését (authorizáció) azonban még meg kell oldanunk. A rendszerben minden jogosultság egy alapszervezethez kötött.
A következő jogosultsági szinteket támogatjuk:
* read: olvasási jog, a felhasználó láthatja az alapszervezet és tagjainak az adatait
* write: írási jog, a felhasználó módosíthatja az alapszervezet tagjainak az adatait, elbírálhatja azok tagsági kérelmeit, valamint rendelkezik az összes read jogosultsággal
* admin: adminisztrátori jog, a felhasználó módosíthatja az alapszervezet felhasználóinak jogait, törölheti őket az alapszervezetből, és szerkesztheti saját alapszervezetének adatait (név, cím, tisztségviselők), valamint rendelkezik az összes write jogosultsággal

Egy felhasználó minden időpontban pontosan egy alapszervezethez tartozik. 

Egy felhasználó egy adott időpontban maximum egy joggal rendelkezhet egy alapszervezetben (amelyiknek a tagja).

### Központi alapszervezet, hierarchia

Az Rákligánál van egy központi alapszervezet, melynek tagjai az összes többi alapszervezet adatait láthatják és módosíthatják. Hogy a rendszer egy kicsit általánosabb legyen, az alapszervezetek között egy hierarchiát vezetünk be, és a fent leírt jogok nem csak a saját alapszervezetre, hanem az összes alszervezetre vonatkoznak. A Rákliga esetében a központi szervezet az összes többi alapszervezet szülője lesz.

A hierarchia figyelembe vételével a jogosultsági szintek a következő módon kerülnek kiterjesztésre:
* read: a felhasználó láthatja az összes gyermek-alapszervezet és azok tagjainak adatait 
* write: a felhasználó módosíthatja bármely gyermek-alapszervezet tagjainak adatait és elbírálhatja azok tagsági kérelmeit
* admin: a felhasználó létrehozhat új gyermek-alapszervezetet, valamint törölhet meglévő gyermek-alapszervezetet, szerkesztheti bármely gyermek-alapszervezet felhasználóinak jogosultságát, valamint mozgathat felhasználókat az alapszervezetek között.

# 1. Felhasználó hozzáadása

A felhasználók self-service módon regisztrálnak a rendszerbe, ezért csupán a megfelelő alapszervezethez kell őket rendelni, és a jogosultsági szintjüket beállítani. (todo: tisztázni, hogy ez hogyan történhet az Azure Portal használatával)

Szükséges jog: admin

# 2. Felhasználó jogosultsági szintjének módosítása

Szükséges jog: admin

# 3. Felhasználó másik alapszervezethez rendelése

Szükséges jog: admin mindkét alapszervezeten, azaz admin jog az alapszervezetek közös osén (todo: lehet, hogy nem lehet megcsinálni Azure AD B2C-vel!)

# 4. Felhasználó "törlése"

Igazából magát a felhasználót nem töröljük, hiszen saját magát regisztrálta, csupán a jogosulságait vesszük el és töröljük az alapszervezetbol.

Szükséges jog: admin