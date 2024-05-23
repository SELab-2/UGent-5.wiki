Zonder daarvoor automatische testscripts te moeten schrijven, kan je een aantal basisvereisten opstellen waaraan de indieningen voor je project moeten voldoen. Bij het aanmaken of aanpassen van een project kan je een aantal regels opstellen die aangeven welke bestanden verplicht of verboden zijn.

Deze regels ondersteunen filename expansion en worden ook toegepast op de inhoud van ingediende zip-bestanden. De volgende patronen worden ondersteund:

| Patroon | Betekenis                            |
|---------|--------------------------------------|
|`*`      | Matcht alles                         |
|`?`      | Matcht één karakter                  |
|`[abc]`  | Matcht één karakter in `abc`         |
|`[!abc]` | Matcht één karakter niet in `abc`    |

Een verplichte regel is voldaan wanneer er ten minste één bestand voldoet aan de regel (bv. er moet een verslag `verslag.pdf` aanwezig zijn). Een verboden regel is voldaan wanneer geen enkel bestand in de indiening matcht met de regel (bv. er mag geen enkel gecompileerd bestand aanwezig zijn).

## Enkele voorbeelden

De student moet een bestand `submission.py` indienen.
```sh
# verplicht
submission.py
```

De student moet een verslag indienen in de subfolder `extra`.
```sh
# verplicht
extra/*.pdf
```

De student mag geen gecompileerde bestanden indienen in een Java-project.
```sh
# verboden
*.class
```

De student mag geen bestanden indienen met een enkele letter als bestandsextensie (bv. `out.o`)
```sh
# verboden
*.?
```

De student moet op zijn minst één bestand `antwoord_x.txt` indienen, waarbij `x` een getal is van 1 tot 5.
```sh
# verplicht
antwoord_[12345].txt
```

