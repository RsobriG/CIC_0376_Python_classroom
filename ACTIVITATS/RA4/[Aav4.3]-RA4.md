# Activitat 4.3 — Transformació de strings i llistes amb for

## Fitxa de l'activitat

| | |
| :--- | :--- |
| **Mòdul** | 0376. Implementació d'aplicacions web |
| **Resultat d'aprenentatge** | RA4. Aplica bucles `for` per recórrer seqüències i defineix funcions per resoldre problemes iteratius. |
| **Tipus** | Activitat d'aprenentatge  |
| **Avaluació** | Apte / No Apte |
| **Modalitat** | Individual |

## Objectiu

Practicar la construcció d'un nou string o d'una nova llista recorrent-ne un altre amb `for`: transformar, filtrar, invertir i recórrer per posició amb `range(len(...))`.

## Avaluació

Aquesta activitat s'avalua amb APTE / NO APTE.

## Enunciat

1. **Majúscules lletra a lletra.** Donat `text = "Institut CIC"`, construeix amb un `for` un nou string amb totes les lletres en majúscules. No pots fer servir `.upper()` sobre tot el string: aplica'l a cada caràcter.

2. **Filtratge.** Donada `paraules = ["sol", "cotxe", "mar", "bicicleta", "flor"]`, construeix una nova llista `llargues` amb només les paraules de més de 3 lletres.

3. **Transformació.** Amb la mateixa llista, construeix una nova llista `longituds` amb la longitud de cada paraula, en el mateix ordre.

4. **Invertir.** Donat `nom = "python"`, construeix amb un `for` el string invertit (sense slicing). Després comprova en una línia que el resultat és igual a `nom[::-1]`.

5. **Per posició.** Donat `text2 = "Programa"`, construeix amb `for` i `range(len(text2))` un string amb només els caràcters de les posicions **senars** (1, 3, 5...). Escriu també l'expressió de slicing que dona el mateix resultat.

6. **Immutabilitat.** Escriu en un comentari quin error dona `text[0] = "i"` i per què. Després, sense modificar `text`, crea una variable `text_nou` que valgui `"institut CIC"` fent servir concatenació i slicing.

## Depuració amb VSCode

El següent codi hauria d'imprimir `"PYTHON"`, però només imprimeix `"N"`:

```python
text = "python"
for c in text:
    resultat = ""
    resultat += c.upper()
print(resultat)
```

1. Posa un breakpoint a la línia `resultat += c.upper()` i executa amb F5.
2. A cada volta, mira a la finestra de variables quin valor té `c` i quin valor té `resultat` **abans** i **després** de fer "step over".
3. Identifica la línia que fa que `resultat` no creixi.
4. Corregeix el bug i explica per escrit (2-3 línies) la causa. És un error de sintaxi, d'execució o de lògica?

## Com entregar-ho

Un fitxer `.py` amb els 6 exercicis i el codi corregit, més una captura de pantalla del depurador aturat a la segona o tercera volta del bucle, amb la finestra de variables visible.
