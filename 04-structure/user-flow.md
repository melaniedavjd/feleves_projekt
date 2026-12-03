[Megnyitás / Mai napom]
  |
  |-- (koppint: "+ Új elem") --> [Új teendő / piszkozat felvétele]
  |                                   |-- (név üres / rányom: mégse) --> [Mai napom]
  |                                   |-- (mentés: piszkozat) --> [Mai napom: piszkozat elmentve]
  |                                   |-- (mentés: teendő) --> [Mai napom: teendő felvéve]
  |
  |-- (koppint: piszkozat teendővé alakítása) --> [Mai napom: teendővé alakítva]
  |-- (koppint: teendő kipipálása) --> [Mai napom: kész állapot]
  |
  |-- (koppint: Elmaradt dolgok) --> [Elmaradt dolgok]
  |                                     |-- (üres lista) --> [Elmaradt dolgok: nincs elmaradt tétel] --> (vissza) --> [Mai napom]
  |                                     |-- (visszalépés) --> [Mai napom]
  |                                     |-- (teendő kiválasztása + áthelyezés indítása) --> [Másik nap választása]
  |                                                                                            |-- (visszalépés) --> [Elmaradt dolgok]
  |                                                                                            |-- (cél nap kiválasztása) --> [Nap-összehangolás]
  |                                                                                                                               |-- (mégse) --> [Elmaradt dolgok]
  |                                                                                                                               |-- (másik nap választása) --> [Másik nap választása]
  |                                                                                                                               |-- <Rombus: túl zsúfolt?>
  |                                                                                                                                     |-- igen (figyelmeztetés) --> (másik nap / jóváhagyás)
  |                                                                                                                                     |-- nem --> (jóváhagyás) --> [Mai napom / frissített lista]
  |
  |-- (koppint: Közelgő napok) --> [Közelgő napok]
                                     |-- (napok közötti váltás + teendők megnézése) --> [Közelgő napok: kiválasztott nap]
                                     |-- (új elem indítása a napra) --> [Új teendő / piszkozat felvétele: cél nap = kiválasztott nap]
                                                                          |-- (mentés) --> [Közelgő napok: frissített nap]
                                                                          |-- (mégse) --> [Közelgő napok]