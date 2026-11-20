# Activitat 4.5 — Funcions I: def, return i signatures de crida

## Fitxa de l'activitat

| | |
| :--- | :--- |
| **Mòdul** | 0376. Implementació d'aplicacions web |
| **Resultat d'aprenentatge** | RA4. Aplica bucles `for` per recórrer seqüències i defineix funcions per resoldre problemes iteratius. |
| **Tipus** | Activitat d'aprenentatge  |
| **Avaluació** | Apte / No Apte |
| **Modalitat** | Individual |

## Objectiu

Definir i cridar funcions pròpies amb `def`, retornar valors amb `return`, distingir `print` de `return` i passar arguments posicionals i per nom.

## Avaluació

Aquesta activitat s'avalua amb APTE / NO APTE.

## Enunciat

1. **Primera funció.** Defineix una funció `saluda(nom)` que imprimeixi `Hola, <nom>!`. Crida-la dues vegades amb noms diferents.

2. **return.** Defineix `area_rectangle(base, altura)` que **retorni** l'àrea. Després, amb les llistes `bases = [2, 4, 1]` i `altures = [3, 5, 10]` (el rectangle `i` té la base `bases[i]` i l'altura `altures[i]`), suma l'àrea dels tres rectangles amb un `for` i `range(len(bases))`, cridant la funció a cada volta, i imprimeix el total.

3. **Funció amb bucle.** Defineix `compta_vocals(text)` que retorni quantes vocals (`a`, `e`, `i`, `o`, `u`, en minúscules o majúscules) té el text. Prova-la amb `"Institut CIC"` i amb `"Python"`.

4. **Signatures de crida.** Defineix `preu_final(preu, descompte)` que retorni el preu amb el descompte (en %) aplicat. Crida-la **de quatre maneres diferents** amb `preu = 80` i `descompte = 25`: amb arguments posicionals, per nom, per nom en l'ordre contrari i barrejant-los. Les quatre han de donar el mateix resultat.
   Després, escriu en un comentari quin error donen aquestes dues crides i per què: `preu_final(80)` i `preu_final(descompte=25, 80)`.

5. **print vs return.** Sense executar-ho, escriu en un comentari què mostra aquest codi. Després executa'l i explica la diferència entre les dues funcions.

   ```python
   def doble_print(x):
       print(x * 2)

   def doble_return(x):
       return x * 2

   r1 = doble_print(5)
   r2 = doble_return(5)
   print(r1, r2)
   ```

6. **Diversos return.** Defineix `classifica(nota)` que retorni `"Excel·lent"` si la nota és `>= 9`, `"Aprovat"` si és `>= 5` i `"Suspès"` en cas contrari, fent servir un `return` a cada cas. Després, amb un `for` sobre `notes = [7, 3, 9.5, 5]`, imprimeix cada nota amb la seva classificació.

## Depuració amb VSCode

Aquesta funció hauria de retornar la suma de la llista (`10`), però retorna `3`:

```python
def suma_llista(numeros):
    total = 0
    for n in numeros:
        total += n
        return total

print(suma_llista([3, 5, 2]))
```

1. Posa un breakpoint a la línia del `print` i executa amb F5.
2. Quan s'aturi, fes **"step into" (F11)** per entrar dins de la funció. Comprova que el panell de variables ara mostra les variables **locals** de la funció (`numeros`, `total`, `n`).
3. Continua amb "step over" (F10) i fixa't en quantes voltes fa el `for` abans de sortir de la funció.
4. Corregeix el bug i explica per escrit (2-3 línies) la causa. És un error de sintaxi, d'execució o de lògica?

## Com entregar-ho

Un fitxer `.py` amb els 6 exercicis i el codi corregit, més una captura de pantalla del depurador aturat **dins** de la funció `suma_llista`, amb les variables locals visibles.
