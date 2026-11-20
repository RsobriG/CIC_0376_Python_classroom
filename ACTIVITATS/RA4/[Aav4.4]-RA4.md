# Activitat 4.4 — break, continue, pass i bucles niuats

## Fitxa de l'activitat

| | |
| :--- | :--- |
| **Mòdul** | 0376. Implementació d'aplicacions web |
| **Resultat d'aprenentatge** | RA4. Aplica bucles `for` per recórrer seqüències i defineix funcions per resoldre problemes iteratius. |
| **Tipus** | Activitat d'aprenentatge  |
| **Avaluació** | Apte / No Apte |
| **Modalitat** | Individual |

## Objectiu

Practicar `break`, `continue` i `pass`, les condicions compostes dins d'un bucle i el comportament dels bucles `for` niuats.

## Avaluació

Aquesta activitat s'avalua amb APTE / NO APTE.

## Enunciat

1. **break.** Escriu un `for` sobre `range(1, 21)` que s'aturi just quan trobi el primer múltiple de `7` i que imprimeixi aquest número.

2. **continue.** Escriu un `for` sobre `range(1, 21)` que imprimeixi tots els números **excepte** els múltiples de `3`, fent servir `continue`.

3. **Condició composta.** Escriu un `for` sobre `range(1, 31)` que imprimeixi només els números que són múltiples de `3` **i** senars. Després, canvia la condició perquè imprimeixi els que són múltiples de `5` **o** de `7`.

4. **pass.** Copia aquest codi i executa'l. Després canvia `pass` per `continue` i torna'l a executar. Explica en un comentari què canvia i per què.

   ```python
   for n in [4, -1, 7, -3]:
       if n < 0:
           pass
       print(n)
   ```

5. **Bucles niuats.** Escriu dos `for` niuats que imprimeixin totes les combinacions `fila columna` per a `fila` de `0` a `2` i `columna` de `0` a `1` (6 combinacions). Després, afegeix un `break` dins del bucle intern quan `columna == 1` i explica en un comentari quantes combinacions s'imprimeixen ara i per què.

6. **Predicció.** Sense executar-ho, escriu en un comentari què imprimeix aquest fragment. Després executa'l i comprova si l'has encertat.

   ```python
   for i in range(3):
       for j in range(3):
           if j == i:
               break
           print(i, j)
   ```

## Depuració amb VSCode

El següent codi hauria d'aturar-se completament en trobar el primer número negatiu de la llista, però continua processant la resta:

```python
dades = [4, 8, -2, 6, -5, 3]
for n in dades:
    if n < 0:
        continue
    print("Processant:", n)
```

1. Posa un breakpoint a la línia de l'`if` i executa amb F5.
2. Fes "step over" i observa què fa el programa quan `n` val `-2`: cap a quina línia salta?
3. Identifica quina paraula clau s'hauria d'utilitzar en lloc de la que hi ha.
4. Corregeix-ho i explica per escrit (2-3 línies) la diferència entre `break`, `continue` i `pass` en aquest codi.

## Com entregar-ho

Un fitxer `.py` amb els 6 exercicis i el codi corregit, més una captura de pantalla del depurador aturat quan `n` val `-2`, amb la finestra de variables visible.
