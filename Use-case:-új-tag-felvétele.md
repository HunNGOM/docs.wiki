# 1. Új tag kérelme

A potenciális új tag felvételi kérelmet ad be. Ennek során bejelentkezik a rendszerbe egy, az Azure Active Directory B2C által támogatott felhasználói azonosítóval (pl. Google, Facebook, Microsoft Live), majd kitölt egy webes űrlapot. Itt a következő adatokat adja meg:
* Alapszervezet (listából választva)
* Név
* Nem
* Kapcsolattartási adatok (todo: részletezni)
* Tagság típusa (todo: tisztázni a pártoló tagot)
* Belépés dátuma (todo: erre szükség van, vagy mindig a kérelem benyújtásának dátuma legyen?)

# 2.a. Kérelem elfogadása

Az adott alapszervezethez beérkezett kérelmeket a rendszer listázza. 

**Kérdés: ki láthatja ezt a listát?**
Lehetséges opció: Az alapszervezetek felhasználói read (olvasási) és a write (írási) és admin (adminisztrációs) jogokkal rendelkezhetnek. (Nem minden felhasználó rendelkezik bármilyen joggal!) A központi alapszervezetben adott joggal rendelkező felhasználók az összes többi alapszervezetben is rendelkeznek az adott joggal.
A listát a read joggal rendelkező felhasználók láthatják.

Az alapszervezetben write joggal rendelkező felhasználók elfogadhatják a belépési kérelmeket. Ezután a kérelmező az alapszervezet tagja lesz.

# 2.b. Kérelem elutasítása

A write joggal rendelkező felhasználók el is utasíthatják a kérelmeket. Ebben az esetben a kérelmező nem lesz tag, és az elutasítás ténye rögzítésre kerül. (todo: adatvédelem tisztázása!)