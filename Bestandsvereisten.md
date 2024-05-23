Zonder daarvoor automatische testscripts te moeten schrijven, kan je een aantal basisvereisten opstellen waaraan de indieningen voor je project moeten voldoen. Bij het aanmaken of aanpassen van een project kan je een aantal regels opstellen die aangeven welke bestanden verplicht of verboden zijn.

Deze regels ondersteunen [filename expansion](https://en.wikibooks.org/wiki/Guide_to_Unix/Explanations/Quoting_and_Filename_Expansion) en worden toegepast op de inhoud van ingediende zip-bestanden.

De volgende patronen worden ondersteund:

| Patroon | Betekenis                            |
|---------|--------------------------------------|
|`*`      | Matcht alles                         |
|`?`      | Matcht eender welk enkel karakter    |
|`[abc]`  | Matcht eender welk karakter in `abc` |
|`[!abc]` | Matcht elk karakter niet in `abc`    |

## Enkele voorbeelden

De student moet een bestand `submission.py` indienen.

```
# verplicht
submission.py
```

De student moet een verslag indienen in de subfolder `extra`.

```
# verplicht
extra/*.pdf
```

De student mag geen gecompileerde bestanden indienen in een Java-project.

```
# verboden
*.class
```


