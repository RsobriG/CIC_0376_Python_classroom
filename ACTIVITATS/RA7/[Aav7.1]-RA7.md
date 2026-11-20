# Activitat 7.1 — Mòduls: math, random, datetime i pydoc

## Fitxa de l'activitat

| | |
| :--- | :--- |
| **Mòdul** | 0376. Implementació d'aplicacions web |
| **Resultat d'aprenentatge** | RA7. Utilitza mòduls de la llibreria estàndard, treballa amb fitxers, gestiona errors, prova el codi i es prepara per a la certificació IT Specialist – Python de Certiport. |
| **Tipus** | Activitat d'aprenentatge  |
| **Avaluació** | Apte / No Apte |
| **Modalitat** | Individual |

## Objectiu

Crear un mòdul propi documentat, importar-lo de diverses maneres, fer servir els mòduls `math`, `random` i `datetime` de la llibreria estàndard i generar-ne la documentació amb `pydoc`.

## Avaluació

Aquesta activitat s'avalua amb APTE / NO APTE.

## Enunciat

1. **Mòdul propi.** Crea un fitxer `botiga.py` que comenci amb un docstring de mòdul (`"""Funcions de càlcul de preus per a la botiga."""`) i que tingui aquestes tres funcions, totes amb docstring:
   - `preu_amb_iva(preu, iva=21)`: retorna el preu amb el percentatge d'`iva` afegit.
   - `aplicar_descompte(preu, percentatge)`: retorna el preu després d'aplicar el descompte.
   - `caixes_necessaries(unitats, per_caixa)`: retorna quantes caixes calen per enviar `unitats` productes si a cada caixa n'hi caben `per_caixa`. Fes servir `math.ceil()` (25 unitats en caixes de 6 → 5 caixes).

2. **Formes d'importar.** Crea un fitxer `principal.py` que:
   - importi `botiga` sencer (`import botiga`) i cridi `botiga.preu_amb_iva(100)`;
   - importi només `aplicar_descompte` amb `from botiga import aplicar_descompte` i el cridi sense prefix;
   - importi `math` amb l'àlies `m` (`import math as m`) i imprimeixi `m.pi`.

   Imprimeix els tres resultats.

3. **`__name__`.** Afegeix al final de `botiga.py` un bloc `if __name__ == "__main__":` que imprimeixi `caixes_necessaries(25, 6)`. Executa primer `botiga.py` i després `principal.py`, i explica en un comentari per què el `5` només surt en un dels dos casos.

4. **Arrodoniments.** **Abans d'executar-lo**, escriu en un comentari què imprimirà cada línia d'aquest codi. Després executa'l i corregeix les prediccions que hagis fallat:

   ```python
   import math
   for x in [3.7, -3.7, -3.2]:
       print(x, math.ceil(x), math.floor(x), math.trunc(x), round(x))
   print(-7 % 3, math.fmod(-7, 3))
   print(math.nan == math.nan, math.isnan(math.nan))
   ```

5. **Simulació amb `random`.** Simula 600 tirades d'un dau amb `random.randint()` i compta quantes vegades surt cada número de l'1 al 6 (fes servir una llista de 6 comptadors). Imprimeix els resultats. Després canvia `randint` per `randrange` de manera que el resultat sigui el mateix, i explica en un comentari quins arguments has hagut de canviar i per què.

6. **Dates.** Amb `datetime`:
   - imprimeix la data d'avui amb el format `dd/mm/aaaa` (`strftime`);
   - imprimeix el dia de la setmana en català fent servir `weekday()` i la llista `["dilluns", "dimarts", "dimecres", "dijous", "divendres", "dissabte", "diumenge"]`;
   - imprimeix quants dies falten per a l'examen de certificació (`datetime.date(2027, 5, 3)`).

7. **`pydoc`.** Executa al terminal `python -m pydoc botiga` i després `python -m pydoc -w botiga`, i obre el fitxer `botiga.html` que s'ha generat. Després treu el docstring de `caixes_necessaries`, torna a generar la documentació i explica en un comentari què ha canviat.

## Depuració amb VSCode

Aquest codi hauria de comptar quantes de les dates de la llista cauen en cap de setmana (dissabte 10 i diumenge 11 d'abril: hauria de donar `2`), però imprimeix `1`:

```python
import datetime

dates = [datetime.date(2027, 4, 9), datetime.date(2027, 4, 10),
         datetime.date(2027, 4, 11), datetime.date(2027, 4, 12)]
cap_de_setmana = 0
for d in dates:
    if d.weekday() > 5:
        cap_de_setmana += 1
print(cap_de_setmana)
```

1. Posa un breakpoint a la línia de l'`if` i executa amb F5.
2. Al panell **Watch**, afegeix l'expressió `d.weekday()` i fes F5 a cada volta per veure quin valor té cada data.
3. Identifica quina data no es compta i per què.
4. Corregeix el bug i explica per escrit (2-3 línies) la causa. És un error de sintaxi, d'execució o de lògica?

## Com entregar-ho

Els fitxers `botiga.py`, `principal.py` i `activitat_7_1.py` (exercicis 4-6 amb els comentaris), el fitxer `botiga.html` generat amb `pydoc`, el codi de depuració corregit, i una captura de pantalla del depurador amb el panell Watch mostrant `d.weekday()`.
