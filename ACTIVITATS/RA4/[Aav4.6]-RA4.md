# Activitat 4.6 — Funcions II: valors per defecte, pass, comentaris i docstrings

## Fitxa de l'activitat

| | |
| :--- | :--- |
| **Mòdul** | 0376. Implementació d'aplicacions web |
| **Resultat d'aprenentatge** | RA4. Aplica bucles `for` per recórrer seqüències i defineix funcions per resoldre problemes iteratius. |
| **Tipus** | Activitat d'aprenentatge  |
| **Avaluació** | Apte / No Apte |
| **Modalitat** | Individual |

## Objectiu

Fer servir paràmetres amb valors per defecte, construir l'esquelet d'un programa amb `pass` i documentar les funcions amb comentaris i docstrings.

## Avaluació

Aquesta activitat s'avalua amb APTE / NO APTE.

## Enunciat

1. **Un valor per defecte.** Defineix `potencia(base, exponent=2)` que retorni `base` elevat a `exponent`. Després, amb un `for` sobre `numeros = [1, 2, 3, 4]`, imprimeix el quadrat de cada número (sense passar l'exponent) i el cub (passant-lo per nom).

2. **Diversos valors per defecte.** Defineix `preu_final(preu, descompte=0, iva=21)` que apliqui primer el descompte (en %) i després l'IVA (en %) i retorni el resultat. Calcula i imprimeix:
   - el preu final de 100 € sense descompte i amb l'IVA general;
   - el preu final de 100 € amb un 10 % de descompte;
   - el preu final de 100 € **sense descompte** i amb un IVA del 10 %, sense escriure el valor del descompte a la crida.

3. **Ordre dels paràmetres.** Escriu en un comentari quin error dona aquesta definició i com s'ha de reescriure perquè funcioni sense canviar el valor per defecte:

   ```python
   def saluda(salutacio="Hola", nom):
       print(salutacio, nom)
   ```

4. **Esquelet amb pass.** Escriu l'esquelet d'un programa que analitzi una llista de notes, amb aquestes tres funcions buides (només `pass` al cos): `mitjana(notes)`, `nota_maxima(notes)` i `compta_aprovats(notes, nota_minima=5)`. Afegeix a sota les crides amb `notes = [6, 3.5, 8, 4, 9.5]` i executa el fitxer: ha de funcionar sense errors. Escriu en un comentari què imprimeix cada crida i per què.

5. **Implementació.** Implementa les tres funcions de l'exercici 4 amb `for` (sense `sum()`, `max()` ni `len()`, tret de `len()` a la mitjana si vols). Comprova que `compta_aprovats` també funciona passant una altra nota mínima, per exemple `7`.

6. **Documentació.** Afegeix un docstring a cadascuna de les tres funcions (una línia de resum i, a sota, què rep i què retorna) i un comentari `#` on creguis que cal explicar el perquè d'alguna línia. Al final del fitxer, crida `help(compta_aprovats)` i imprimeix `mitjana.__doc__`.

## Depuració amb VSCode

Aquest codi hauria d'imprimir quantes notes són més grans que 5 (`3`), però dona un error:

```python
def compta_superiors(numeros, limit=10):
    """Retorna quants números de la llista són més grans que limit."""
    compte = 0
    for n in numeros:
        if n > limit:
            compte += 1
    return compte

notes = [4, 7, 9, 5, 8]
print(compta_superiors(5, notes))
```

1. Executa el programa i apunta el missatge d'error exacte.
2. Posa un breakpoint a la línia del `print`, executa amb F5 i fes **"step into" (F11)**.
3. Mira al panell de variables quin valor han rebut `numeros` i `limit`.
4. Corregeix la crida de **dues maneres diferents** (una amb arguments posicionals i una amb arguments per nom) i explica per escrit (2-3 línies) la causa del bug. És un error de sintaxi, d'execució o de lògica?

## Com entregar-ho

Un fitxer `.py` amb els 6 exercicis i el codi corregit, més una captura de pantalla del depurador aturat dins de `compta_superiors` amb el panell de variables visible (amb els valors originals, abans de corregir la crida).
