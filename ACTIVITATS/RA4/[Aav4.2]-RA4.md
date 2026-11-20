# Activitat 4.2 — Sumatoris, comptadors, cerca i validació amb for

## Fitxa de l'activitat

| | |
| :--- | :--- |
| **Mòdul** | 0376. Implementació d'aplicacions web |
| **Resultat d'aprenentatge** | RA4. Aplica bucles `for` per recórrer seqüències i defineix funcions per resoldre problemes iteratius. |
| **Tipus** | Activitat d'aprenentatge  |
| **Avaluació** | Apte / No Apte |
| **Modalitat** | Individual |

## Objectiu

Practicar els patrons bàsics de recorregut amb `for`: acumulador (suma i mitjana), comptador condicional, màxim i mínim, cerca amb bandera (*flag*) i validació de tots els elements d'una seqüència.

## Avaluació

Aquesta activitat s'avalua amb APTE / NO APTE.

## Enunciat

Fes servir aquestes dades a tots els exercicis:

```python
vendes = [120, 85, 200, 40, 150, 95]          # euros venuts cada dia
inventari = ["cable", "carregador", "auriculars", "funda"]
edats = [22, 19, 17, 25, 20]
```

1. **Suma i mitjana.** Calcula amb un `for` (sense `sum()`) la suma total de `vendes` i imprimeix-la. Després calcula i imprimeix la mitjana. En un comentari, digues de quin tipus és la mitjana i per què.

2. **Comptador condicional.** Compta amb un `for` quants dies s'ha venut **més de 100 €** i imprimeix el resultat.

3. **Màxim i mínim.** Calcula amb un sol `for` (sense `max()` ni `min()`) el valor més alt i el més baix de `vendes`.
   Després, amb `temperatures = [-3, -7, -1, -5]`, calcula el màxim inicialitzant la variable a `0` i torna-ho a fer inicialitzant-la amb `temperatures[0]`. Explica en un comentari per què un dels dos resultats és incorrecte.

4. **Cerca.** Demana a l'usuari un nom de producte amb `input()` i, amb un `for` i una variable booleana, comprova si és a l'`inventari`. Imprimeix `"Trobat"` o `"No trobat"`.
   Després, fes el mateix sense `for`, amb l'operador `in`, i comprova que dona el mateix resultat.

5. **Validació.** Amb un `for` i una variable `tots_majors`, comprova si **totes** les `edats` són `>= 18`. Al mateix bucle, compta quantes persones són menors de 18. Imprimeix els dos resultats.

6. **Comprovació.** Al final del fitxer, escriu una sola línia de `print` que mostri `sum(vendes)`, `len(vendes)`, `max(vendes)` i `min(vendes)`, i comprova que coincideixen amb els resultats dels exercicis 1 i 3.

## Depuració amb VSCode

El següent codi hauria de dir si `"funda"` és a l'inventari, però sempre diu `"No trobat"` encara que hi sigui:

```python
inventari = ["cable", "carregador", "auriculars", "funda"]
trobat = False
for article in inventari:
    if article == "funda":
        trobat = False
if trobat:
    print("Trobat")
else:
    print("No trobat")
```

1. Posa un breakpoint a la línia de dins de l'`if` i executa amb F5.
2. Quan el programa s'aturi, mira a la finestra de variables quin valor té `article` i quin valor té `trobat`.
3. Fes "step over" i comprova si `trobat` canvia de valor.
4. Corregeix el bug i explica per escrit (2-3 línies) la causa. És un error de sintaxi, d'execució o de lògica? Per què?

## Com entregar-ho

Un fitxer `.py` amb els 6 exercicis i el codi corregit, més una captura de pantalla del depurador aturat dins de l'`if` quan `article` val `"funda"`, amb la finestra de variables visible.
