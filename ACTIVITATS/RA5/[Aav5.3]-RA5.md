# Activitat 5.3 — Llistes i bucles

## Fitxa de l'activitat

| | |
| :--- | :--- |
| **Mòdul** | 0376. Implementació d'aplicacions web |
| **Resultat d'aprenentatge** | RA5. Utilitza llistes per emmagatzemar i processar col·leccions de dades. |
| **Tipus** | Activitat d'aprenentatge  |
| **Avaluació** | Nota de 0 a 100 |
| **Modalitat** | Individual |

## Objectiu

Practicar el recorregut, filtratge i transformació de llistes amb bucles `for`.

## Avaluació

Aquesta activitat s'avalua **sobre 100**. Els punts de cada apartat són entre parèntesis.

## Enunciat

Crea un fitxer `activitat_5_3.py` amb la llista de partida:

```python
notes = [3, 7, 5, 9, 4, 6, 10, 2]
```

1. **(5 punts)** Recorre `notes` amb un `for` i imprimeix cada nota.
2. **(10 punts)** Utilitzant un `for` i un acumulador, calcula i imprimeix la **suma total** de les notes.
3. **(10 punts)** Utilitzant un `for` i un comptador, calcula i imprimeix **quantes notes són aprovat** (>=5).
4. **(10 punts)** Crea una llista nova `aprovades` amb un `for` que contingui només les notes >= 5 (filtratge).
5. **(10 punts)** Crea una llista nova `sobre10` amb un `for` que contingui cada nota multiplicada per 10
   (transformació).
6. **(10 punts)** Utilitzant `enumerate()`, imprimeix cada nota amb la seva posició en el format
   `"Alumne 0: nota 3"`.
7. **(10 punts)** Calcula la nota **mitjana** (suma total / nombre de notes) i imprimeix-la.
8. **(Opcional, no puntua)** Escriu amb una *list comprehension* l'equivalent de l'exercici 4.
9. **(15 punts)** Afegeix `import random` al principi del fitxer i, amb la llista `notes`:
   - tria i imprimeix una nota a l'atzar amb `random.choice()`;
   - imprimeix 3 notes diferents a l'atzar amb `random.sample()`;
   - crea una còpia de `notes`, barreja-la amb `random.shuffle()` i imprimeix la còpia i l'original.
   Explica en un comentari què retorna `random.shuffle()` i per què has fet una còpia abans.

## Depuració amb VSCode (15 punts)

El fitxer `bug_5_3.py` (crea'l amb aquest contingut) hauria de calcular quantes notes són aprovat, però
sempre retorna 0:

```python
notes = [3, 7, 5, 9, 4, 6, 10, 2]
comptador = 0

for n in notes:
    comptador = 0
    if n >= 5:
        comptador += 1

print("Aprovats:", comptador)
```

1. Posa un breakpoint dins del `for`, a la línia `comptador = 0`.
2. Executa el depurador i fes "Step Over" repetidament, mirant com evoluciona `comptador` al panell
   "Variables" a cada volta del bucle.
3. Identifica exactament per què `comptador` no arriba mai a acumular-se.
4. Corregeix el bug i explica per escrit (2-3 línies) la causa.

## Com entregar-ho (5 punts)

Un fitxer `.py` amb els exercicis resolts, el fitxer `bug_5_3.py` corregit, l'explicació, i una
captura de pantalla del depurador amb el "watch" de `comptador` visible durant diverses iteracions.
