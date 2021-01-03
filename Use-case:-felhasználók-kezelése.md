# Alapkoncenpció

Fontos, hogy a tagok adatait csak az arra jogosultak láthassák és kezelhessék.

## Azonosítás

A felhasználók kezelésére javasoljuk az Azure Active Directory B2C rendszerének használatát, amelybe bárki be tud lépni, aki egy ismert szolgáltatónál felhasználóval rendelkezik. Ezzel a felhasználók azonosítását (authentikáció) megoldottnak tekintjük.

## Jogosultságkezelés

A felhasználók jogosultságkezelését (authorizáció) azonban még meg kell oldanunk. A rendszerben minden jogosultság egy alapszervezethez kötött.
A következő jogosultságokat támogatjuk:
* read: olvasási jog, a felhasználó láthatja az alapszervezet és tagjainak az adatait
* write: írási jog, a felhasználó módosíthatja az alapszervezet tagjainak az adatait
* admin: adminisztrátori jog, a felhasználó módosíthatja az alapszervezet felhasználóinak jogait, és szerkesztheti saját alapszervezetének adatait (név, cím, tisztségviselők)

Egy felhasználó minden időpontban pontosan egy alapszervezethez tartozik.

### Központi alapszervezet, hierarchia

Az Rákligánál van egy központi alapszervezet, melynek tagjai az összes többi alapszervezet adatait láthatják és módosíthatják. Hogy a rendszer egy kicsit általánosabb legyen, az alapszervezetek között egy hierarchiát vezetünk be, és a fent leírt jogok nem csak a saját alapszervezetre, hanem az összes alszervezetre vonatkoznak. A Rákliga esetében a központi szervezet az összes többi alapszervezet szülője lesz.

A hierarchia figyelembe vételével a jogok a következő módon kerülnek kiterjesztésre:
* write: a felhasználó módosíthatja egy gyermek-alapszervezet adatait (név, cím)
* admin: a felhasználó létrehozhat új gyermek-alapszervezetet, valamint törölhet meglévő gyermek-alapszervezetet