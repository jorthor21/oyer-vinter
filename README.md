# oyer-vinter

Kjørespill i nettleseren: vinterkjøring i Øyer, fra Hafjell alpinanlegg i sør, gjennom Øyer sentrum, til Tingberg og kirken i nord. Laget med Blender og Unity.

## Prøv det lokalt

```
python3 -m http.server 8000
```

Åpne `http://localhost:8000`. `index.html` virker ikke hvis den åpnes direkte som fil.

## Styring

- **Telefon:** knappene på skjermen. Hold telefonen på siden.
- **PC:** WASD eller piltaster, mellomrom for håndbrekk, R tilbake til veien, C kamera, N dag/kveld.

## Filer

- `index.html`: siden rundt spillet
- `game/`: spillet, bygget fra Unity-prosjektet (rediger det der, ikke her). `.pak`-filene er gzip-komprimerte og pakkes ut i nettleseren.

## Kilder

Kart © OpenStreetMap-bidragsytere (ODbL). Høydedata © Kartverket. Teksturer fra Poly Haven (CC0).
