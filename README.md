# oyer-vinter

Kjørespill i nettleseren: fri vinterkjøring på alle veier i Øyer fra Hunder i sør til Kongsvegen 419 i nord. Laget med Blender og Unity.

## Prøv det lokalt

```
python3 -m http.server 8000
```

Åpne `http://localhost:8000`. `index.html` virker ikke hvis den åpnes direkte som fil.

## Styring

- **Kjøretøy:** velg rød bil, firehjulstrekker eller gårdstraktor med snøfres på startsiden. Bytt underveis med knappen «Bytt» eller V (eller tastene 1–3). Snøfresen slås av og på med «Fres av / på» eller F.
- **Trafikk:** andre biler, busser og lastebiler kjører på veiene, og det står parkerte biler på parkeringsplassene fra kartet.
- **Hafjell:** gondolen, stolheisen og to skitrekk går i de ekte traseene. Master og linjer er hentet fra OpenStreetMap.
- **Folk:** noen går tur langs veiene, noen bruker spark, og andre venter på bussen. I Hafjell kjører skiløpere ned de ekte løypene og tar heisen opp igjen. Alle går unna for bilen din.
- **Til fots:** trykk E (eller «Gå ut») for å gå ut av bilen og rundt i bygda, og E igjen ved bilen for å kjøre videre. R henter bilen til nærmeste vei.
- **Ski og spark:** ta gondolen, stolheisen eller skitrekkene opp i Hafjell (E ved heisen) og stå på ski ned. K tar skiene av og på, B henter sparken.
- **Pizzabud:** gå bort til den svarte bilen ved pizzarestauranten i Øyer sentrum og sett deg inn. Du får ordrer, minikart og veiviser til ekte adresser. Uoffisielt hobbyprosjekt, ikke laget av eller for restauranten.
- **Telefon:** knappene på skjermen. Hold telefonen på siden.
- **PC:** WASD eller piltaster, mellomrom for håndbrekk, R tilbake til veien, C kamera, N dag/kveld.

## Filer

- `index.html`: siden rundt spillet
- `game/`: spillet, bygget fra Unity-prosjektet (rediger det der, ikke her). `.pak`-filene er gzip-komprimerte og pakkes ut i nettleseren.

## Kilder

Kjøretøyene er egne modeller uten merker og etterligner ikke bestemte fabrikater.

Kart © OpenStreetMap-bidragsytere (ODbL). Høydedata © Kartverket. Teksturer fra Poly Haven (CC0).

Husene langs veien mellom Sørbygdsvegen 665 og Øyer kirke, byggene fra Hafjell alpinsenter gjennom Øyer sentrum til stasjonen ved E6, husene langs Kongsvegen fra sentrum til Øyer samfunnshus, husene langs Sørbygdsvegen med noen på Gamlevegen, og noen av husene ved Tingberg, er modellert etter bilder fra Vegbilder, Statens vegvesen (30. juni og 6. juli 2026), brukt under Norsk lisens for offentlige data (NLOD). Modellene er forenklet, satt i vinterdrakt og uten skilt og logoer. Bildene følger ikke med spillet.

Nermo hotell, Hunderfossen (demningen, kraftstasjonen og Eventyrslottet) og Norsk vegmuseum er egne, forenklede modeller laget med bilder som referanse: Nermo Hotell (nermohotell.no), Wikimedia Commons-bilder av PeltonMan, Bjoertvedt, Marcusramberg og Lcl (CC BY-SA 3.0), MikkelMagnus og Erik den yngre (CC BY-SA 4.0) og Stig Sunde (offentlig eie), og flyfoto fra Esri World Imagery. Bildene følger ikke med spillet. Hunderfossen familiepark er bygget opp etter omriss fra Kartverket, kartdata fra OpenStreetMap, parkkartet fra 2023 og bilder fra Hunderfossen Eventyrpark som referanse. Husene, attraksjonene og steinkjempen er egne, forenklede utforminger, og høydene på berg-og-dal-banene er funnet på. Spillet er ikke laget av eller for parken. Plasseringen av den gamle bensinstasjonen er anslått, og veien over demningen er åpnet for biler bare i spillet.

Husene i Bakkevegen, Bokfinkvegen, Lerkevegen, Sisikvegen, Prestgardshågån og Tunfaret har form, takretning og høyde fra Kartverkets overflatemodell (© Kartverket). Farger og vinduer der er stort sett valgt fritt.

**Brøyting:** Åpne telefonen (T eller «Telefon») og ta et brøyteoppdrag. Traktoren freser bort dyp snø fra innkjørsler, parkeringsplasser og veier. Der det ikke er brøytet, går trafikken sakte og biler setter seg fast.

**Hjemme på 665:** Du starter til fots. Bilene står i garasjen og traktoren i teltgarasjen lenger inne på tunet. Gå bort til et kjøretøy og trykk E eller den store knappen. Garasjen har én stor port og et verksted med egen dør. Utsiden er laget etter bilder, innsiden er funnet på.

I traktoren ser du føreren i setet mens du kjører.

**Fly og helikopter:** Helikopteret (H på kartet) står på en plattform ved 665, og skiflyet (F) ved Øyer flystripe på jordet like ved. Gå bort og trykk E eller «Gå inn». W/S er gass og mindre gass (fram og bak i helikopteret), A/D svinger, mellomrom går opp og Shift ned. Flyet trenger fart før det letter. Land før du går ut. Flystripa, plattformen, flyet og helikopteret er funnet på.

**På mobil:** Spillet tegner 30 bilder i sekundet, så telefonen holder seg kjøligere og batteriet varer lenger. Vil du ha mykere bevegelse, velg 60 på startsiden. Valget huskes.
