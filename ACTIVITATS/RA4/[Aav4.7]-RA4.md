# Activitat 4.7 — Problemes integradors: analitzador de text amb funcions

## Fitxa de l'activitat

| | |
| :--- | :--- |
| **Mòdul** | 0376. Implementació d'aplicacions web |
| **Resultat d'aprenentatge** | RA4. Aplica bucles `for` per recórrer seqüències i defineix funcions per resoldre problemes iteratius. |
| **Tipus** | Activitat d'aprenentatge  |
| **Avaluació** | Nota de 0 a 100 |
| **Modalitat** | Individual |

## Objectiu

Resoldre un problema complet dividint-lo en funcions petites que combinen `for`, condicionals i strings, documentar-les i llegir codi d'aquest tipus fent una taula de traça.

## Avaluació

Aquesta activitat s'avalua **sobre 100**. Els punts de cada apartat són entre parèntesis.

## Enunciat

Construiràs un petit analitzador de text. Totes les funcions han de tenir **docstring**, fer servir `return` (no `print`, tret de l'exercici 5) i, si no es diu el contrari, recórrer el text amb `for` en lloc de fer servir mètodes que ja ho facin (`.count()`, `[::-1]`, `max()`).

1. **Vocals (10 punts).** Defineix `es_vocal(c)`, que retorni `True` si el caràcter `c` és una vocal (`a`, `e`, `i`, `o`, `u`, en majúscula o minúscula), i `compta_vocals(text)`, que retorni quantes vocals té el text **cridant `es_vocal`**. Prova-la amb `"Programar"` i `"Institut CIC"`.

2. **Invertir i palíndrom (15 punts).** Defineix `inverteix(text)`, que retorni el text invertit, i `es_palindrom(text)`, que retorni `True` si el text es llegeix igual en tots dos sentits **sense tenir en compte majúscules ni espais**, cridant `inverteix`. Prova-la amb `"radar"`, `"Anita lava la tina"` i `"Python"`.

3. **Paraules (15 punts).** Defineix `compta_paraula(frase, paraula)`, que retorni quantes vegades apareix `paraula` com a **paraula sencera** dins de `frase` (fes servir `.split()` i un `for`). Prova-la amb `frase = "el sol surt i el sol es pon i la solitud queda"` i la paraula `"sol"`. En un comentari, explica per què `frase.count("sol")` dona un resultat diferent.

4. **Paraula més llarga (15 punts).** Defineix `paraula_mes_llarga(frase, minim=1)`, que retorni la paraula més llarga de la frase. Si cap paraula té almenys `minim` lletres, ha de retornar `None`. Prova-la amb la frase de l'exercici 3 sense passar `minim`, i amb `minim=10`.

5. **Informe (15 punts).** Defineix `informe(frase)`, que **imprimeixi** (aquí sí, amb `print`) un informe cridant les funcions anteriors. Per a `informe("Anita lava la tina")` ha de sortir:

   ```
   Paraules: 4
   Vocals: 8
   Paraula més llarga: Anita
   Palíndrom: Sí
   ```

   Crida-la amb `"Anita lava la tina"` i amb la frase de l'exercici 3.

6. **Traça (10 punts).** Sense executar-lo, fes la taula de traça d'aquest codi (una fila per volta, amb els valors de `n` i `total` i què passa a cada volta) i escriu què imprimeix. Després executa'l i comprova-ho.

   ```python
   def suma_fins(numeros, limit=10):
       total = 0
       for n in numeros:
           if n < 0:
               continue
           total += n
           if total > limit:
               return total
       return -1

   print(suma_fins([3, -2, 4, 5, 8]), suma_fins([1, 2], 10))
   ```

## Depuració amb VSCode (15 punts)

Aquest codi hauria d'imprimir `2` (les vocals de `"Hola"`), però imprimeix quatre línies amb `True` i `False` i després `0`:

```python
def es_vocal(c):
    if c.lower() in "aeiou":
        print(True)
    else:
        print(False)

def compta_vocals(text):
    compte = 0
    for c in text:
        if es_vocal(c):
            compte += 1
    return compte

print(compta_vocals("Hola"))
```

1. Posa un breakpoint a la línia `if es_vocal(c):` i executa amb F5.
2. Fes **"step into" (F11)** per entrar a `es_vocal`. Mira el panell **Call Stack** (pila de crides): quines funcions hi apareixen i en quin ordre?
3. Torna a `compta_vocals` i comprova quin valor ha retornat `es_vocal`.
4. Corregeix el bug i explica per escrit (2-3 línies) la causa. És un error de sintaxi, d'execució o de lògica?

## Com entregar-ho (5 punts)

Un fitxer `.py` amb els 6 exercicis (la taula de traça de l'exercici 6 en un comentari) i el codi corregit, més una captura de pantalla del depurador aturat dins de `es_vocal` amb el panell Call Stack visible.
