# TEORIA — RA7. Utilitza mòduls de la llibreria estàndard, treballa amb fitxers, gestiona errors, prova el codi i es prepara per a la certificació

Objectiu general: saber importar i utilitzar els mòduls de la llibreria estàndard que pregunta l'examen (`math`, `random`, `datetime`, `os`, `os.path`, `io`, `sys`), documentar el codi amb `pydoc`, llegir i escriure fitxers de text, gestionar errors amb `try`/`except`/`else`/`finally`/`raise`, provar el codi amb `unittest`, depurar programes complets amb VSCode, i arribar preparat/da a l'examen de certificació IT Specialist – Python de Certiport.

---

## Sessió S30 — Mòduls i llibreria estàndard: math, random, datetime i pydoc (05/04/2027)

### Importar mòduls

- Un **mòdul** és un fitxer `.py`. Qualsevol fitxer Python es pot importar des d'un altre.
- La **llibreria estàndard** és el conjunt de mòduls que ja porta Python (`math`, `random`, `datetime`, `os`, `sys`...): no cal instal·lar res.
- Hi ha tres maneres d'importar, i cadascuna canvia **com s'escriu** la crida:

| Import | Com es crida | Què queda disponible |
| :---- | :---- | :---- |
| `import math` | `math.sqrt(16)` | el nom `math` |
| `from math import sqrt, pi` | `sqrt(16)`, `pi` | només `sqrt` i `pi` (el nom `math` **no**) |
| `import math as m` | `m.sqrt(16)` | el nom `m` (àlies) |

- `from math import *` importa tots els noms del mòdul sense prefix. Cal saber-lo reconèixer, però no és bona pràctica: no queda clar d'on surt cada nom i pot tapar variables pròpies.
- `dir(math)` llista els noms que conté un mòdul; `help(math.sqrt)` en mostra la documentació.

### `math`: càlculs i arrodoniments

```python
import math

print(math.sqrt(16))     # 4.0   arrel quadrada (sempre float)
print(math.isqrt(17))    # 4     arrel quadrada entera (int, arrodonida cap avall)
print(math.pow(2, 3))    # 8.0   potència (sempre float); 2 ** 3 dona 8 (int)
print(math.fabs(-3))     # 3.0   valor absolut (sempre float); abs(-3) dona 3
print(math.pi)           # 3.141592653589793  constant: sense parèntesis
```

Les quatre maneres d'"arrodonir" són les preguntes més habituals de l'examen. Fixa't en els **negatius**:

| Funció | Què fa | `3.7` | `-3.7` | `-3.2` |
| :---- | :---- | :---: | :---: | :---: |
| `math.ceil(x)` | cap amunt (al sostre) | `4` | `-3` | `-3` |
| `math.floor(x)` | cap avall (al terra) | `3` | `-4` | `-4` |
| `math.trunc(x)` | treu els decimals (cap a 0), com `int(x)` | `3` | `-3` | `-3` |
| `round(x)` (no és de `math`) | a l'enter més proper | `4` | `-4` | `-3` |

- `ceil`, `floor` i `trunc` retornen **`int`**.
- `math.fmod(a, b)` és el residu de la divisió, com `%`, però sempre retorna `float` i amb negatius es comporta diferent: el resultat té el signe de `a`.

```python
print(7 % 3, math.fmod(7, 3))      # 1 1.0
print(-7 % 3, math.fmod(-7, 3))    # 2 -1.0
```

- `math.frexp(x)` descompon `x` en una tupla `(m, e)` tal que `x == m * 2 ** e`: `math.frexp(8)` dona `(0.5, 4)`.
- `math.nan` és un valor especial *"not a number"* (tipus `float`). **No és igual a res, ni a ell mateix**: `math.nan == math.nan` és `False`. Per comprovar-ho cal `math.isnan(x)`.

### `random`: valors a l'atzar

```python
import random

print(random.random())          # float entre 0.0 (inclòs) i 1.0 (exclòs), p. ex. 0.4729...
print(random.randint(1, 6))     # int entre 1 i 6, ELS DOS INCLOSOS
print(random.randrange(1, 6))   # int entre 1 i 5: com range(), el final NO s'inclou
print(random.randrange(0, 10, 2))   # 0, 2, 4, 6 o 8 (amb pas, com range)
```

- La diferència entre `randint(a, b)` (inclou `b`) i `randrange(a, b)` (no inclou `b`) és la trampa clàssica de l'examen.
- `random.choice`, `random.shuffle` i `random.sample` amb llistes es van veure a la S24.

### `datetime`: dates i hores

```python
import datetime

ara = datetime.datetime.now()          # data i hora actuals
avui = datetime.date.today()           # només la data actual
inici = datetime.date(2027, 4, 5)      # una data concreta (any, mes, dia)

print(inici.year, inici.month, inici.day)   # 2027 4 5
print(inici.weekday())                      # 0   (0 = dilluns ... 6 = diumenge)
print(inici.strftime("%d/%m/%Y"))           # 05/04/2027
```

- `strftime()` (*string format time*) converteix una data en un string amb el format que es demana:

| Codi | Significat | Exemple |
| :---- | :---- | :---- |
| `%d` | dia (2 xifres) | `05` |
| `%m` | mes (2 xifres) | `04` |
| `%Y` | any (4 xifres) | `2027` |
| `%H:%M` | hora i minuts | `09:30` |
| `%A` | nom del dia de la setmana (en anglès) | `Monday` |

- `weekday()` compta des de **0 = dilluns**. (`isoweekday()` compta des de 1 = dilluns, però el que surt a l'examen és `weekday()`.)
- Restar dues dates dona un `timedelta` (una durada), i el seu atribut `.days` diu quants dies hi ha. Sumar un `timedelta` a una data dona una altra data:

```python
examen = datetime.date(2027, 5, 3)
print((examen - inici).days)                    # 28
print(inici + datetime.timedelta(days=7))       # 2027-04-12
```

### Mòduls propis, `__name__` i `pydoc`

- Un fitxer propi (p. ex. `botiga.py`) s'importa igual que un de la llibreria estàndard (`import botiga`), si és a la mateixa carpeta.
- Cada mòdul té la variable especial `__name__`: val `"__main__"` quan s'executa el fitxer directament, i el nom del mòdul (`"botiga"`) quan s'importa. Per això el codi de prova es posa dins d'aquest bloc, i no s'executa quan un altre fitxer fa `import botiga`:

```python
def duplica(x):
    return x * 2

if __name__ == "__main__":
    print(duplica(5))      # només s'executa amb "python botiga.py"
```

- **`pydoc`** (objectiu 4.1.5 de Certiport) genera la documentació d'un mòdul a partir dels seus **docstrings**: el del mòdul (un string entre triples cometes a la **primera línia del fitxer**) i el de cada funció (S19).

```python
"""Funcions de càlcul de preus per a la botiga."""

def preu_amb_iva(preu, iva=21):
    """Retorna preu amb el percentatge d'iva afegit."""
    return preu + preu * iva / 100
```

| Comanda al terminal | Què fa |
| :---- | :---- |
| `python -m pydoc botiga` | Mostra la documentació de `botiga.py` al terminal (com `help(botiga)`) |
| `python -m pydoc -w botiga` | Genera el fitxer `botiga.html` amb la documentació |
| `python -m pydoc math` | Funciona igual amb els mòduls de la llibreria estàndard |

- Una funció sense docstring surt a la documentació només amb la seva signatura (nom i paràmetres): `pydoc` no s'inventa res, només recull el que hi ha escrit.

### Exemples addicionals

```python
# Error típic 1: fer "import math" i cridar sqrt() sense el prefix
import math
print(sqrt(16))
# NameError: name 'sqrt' is not defined
```

```python
# Error típic 2: fer "from random import randint" i escriure "random.randint(...)"
from random import randint
print(random.randint(1, 10))
# NameError: name 'random' is not defined
# ("from X import Y" només deixa disponible el nom Y, no el nom del mòdul X)
```

```python
# Cas límit: arrodonir negatius
import math
print(math.floor(-0.5), math.ceil(-0.5), math.trunc(-0.5))   # -1 0 0
```

```python
# Simulació: quants sisos surten en 600 tirades d'un dau
import random
sisos = 0
for i in range(600):
    if random.randint(1, 6) == 6:
        sisos += 1
print(sisos)   # al voltant de 100 (canvia a cada execució)
```

```python
# Dies que falten per a una data
import datetime
avui = datetime.date(2027, 4, 5)
vacances = datetime.date(2027, 6, 23)
print("Falten", (vacances - avui).days, "dies")   # Falten 79 dies
```

---

## Sessió S31 — Fitxers: lectura, escriptura, os, os.path i io (12/04/2027)

### Obrir i tancar un fitxer

- `open(ruta, mode)` obre un fitxer i retorna un **objecte fitxer**. Quan s'ha acabat, cal tancar-lo amb `f.close()`: fins que no es tanca, el que s'ha escrit pot no haver arribat al disc.
- La forma recomanada és amb **`with`**: el fitxer es **tanca automàticament** en sortir del bloc, fins i tot si hi ha un error a dins.

```python
f = open("dades.txt", "r")      # sense with: cal tancar-lo a mà
contingut = f.read()
f.close()

with open("dades.txt", "r") as f:   # amb with: es tanca sol
    contingut = f.read()
```

| Mode | Què fa | Si el fitxer no existeix | Si ja existeix |
| :---- | :---- | :---- | :---- |
| `"r"` (per defecte) | llegir | `FileNotFoundError` | el llegeix des del principi |
| `"w"` | escriure | el crea | **l'esborra** i escriu des de zero |
| `"a"` | afegir (*append*) | el crea | escriu **al final**, sense esborrar res |
| `"x"` | crear | el crea | `FileExistsError` |

- Afegir `+` (`"r+"`, `"w+"`, `"a+"`) permet llegir i escriure alhora. Cal reconèixer-ho, però als exercicis farem servir els modes simples.

### Llegir

| Mètode | Retorna |
| :---- | :---- |
| `f.read()` | tot el fitxer en un sol `str` |
| `f.read(n)` | els `n` caràcters següents |
| `f.readline()` | la línia següent, **amb** el `\n` final (`""` si ja no en queden) |
| `f.readlines()` | una **llista** amb totes les línies, cadascuna amb el seu `\n` |
| `for linia in f:` | recorre el fitxer línia a línia (la manera més habitual) |

```python
# fitxer colors.txt:
# vermell
# verd
# blau
with open("colors.txt") as f:
    print(f.readline())        # vermell\n  (el print afegeix una línia en blanc)
    print(f.readlines())       # ['verd\n', 'blau\n']  (el que queda)
```

- El fitxer té una **posició actual**: cada lectura continua on s'havia quedat l'anterior. Després d'un `f.read()` sencer, un segon `f.read()` retorna `""`.
- Les línies porten el `\n` al final: cal fer `linia.strip()` abans de comparar-les o convertir-les (`int(linia)` sí que accepta el `\n`, però `linia == "verd"` dona `False`).

### Escriure

- `f.write(text)` escriu un `str` (no un número: `f.write(5)` dona `TypeError`) i **no afegeix el salt de línia**: cal posar `"\n"`. Retorna el nombre de caràcters escrits.

```python
with open("notes.txt", "w") as f:
    f.write("Marta,7.5\n")
    f.write("Jordi," + str(4.2) + "\n")

with open("notes.txt", "a") as f:
    f.write("Anna,9.1\n")
# notes.txt té 3 línies. Si l'últim bloc fos "w", només en tindria 1 (Anna).
```

- `print(..., file=f)` també escriu en un fitxer obert, i en aquest cas sí que afegeix el `\n`.

### `os` i `os.path`: el sistema de fitxers

```python
import os

print(os.getcwd())                     # carpeta de treball actual
print(os.listdir("."))                 # llista de noms de la carpeta
print(os.path.exists("notes.txt"))     # True si existeix (fitxer o carpeta)
print(os.path.isfile("notes.txt"))     # True si existeix i és un fitxer
print(os.path.isdir("dades"))          # True si existeix i és una carpeta
print(os.path.getsize("notes.txt"))    # mida en bytes
ruta = os.path.join("dades", "notes.txt")   # "dades/notes.txt" (o "dades\notes.txt" a Windows)

os.remove("notes.txt")                 # esborra el fitxer (FileNotFoundError si no existeix)
```

- El patró de l'examen per esborrar un fitxer sense error és **comprovar abans**:

```python
if os.path.exists("temporal.txt"):
    os.remove("temporal.txt")
else:
    print("El fitxer no existeix")
```

- `os.path.join()` construeix rutes amb el separador correcte de cada sistema operatiu: és millor que concatenar amb `"/"`.

### `io`: fitxers en memòria

- El mòdul `io` és on Python defineix els objectes fitxer (la funció `open()` és en realitat `io.open()`).
- `io.StringIO` crea un **fitxer de text en memòria**: té els mateixos mètodes (`write`, `read`, `readline`, el `for`...), però no toca el disc. És útil per provar funcions que llegeixen fitxers.

```python
import io

f = io.StringIO("u\ndos\ntres\n")
for linia in f:
    print(linia.strip())     # u / dos / tres

sortida = io.StringIO()
sortida.write("Hola\n")
print(sortida.getvalue())    # Hola   (getvalue() retorna tot el text escrit)
```

### Exemples addicionals

```python
# Error típic 1: llegir un fitxer que no existeix
with open("no_existeix.txt") as f:
    print(f.read())
# FileNotFoundError: [Errno 2] No such file or directory: 'no_existeix.txt'
```

```python
# Error típic 2: escriure un número
with open("resultat.txt", "w") as f:
    f.write(42)
# TypeError: write() argument must be str, not int   ->  f.write(str(42))
```

```python
# Cas límit: llegir dues vegades
with open("colors.txt") as f:
    a = f.read()
    b = f.read()
print(len(a) > 0, b == "")   # True True   (la segona lectura comença al final)
```

```python
# Patró complet: llegir, processar i escriure el resultat en un altre fitxer
with open("notes.txt") as entrada, open("aprovats.txt", "w") as sortida:
    for linia in entrada:
        nom, nota = linia.strip().split(",")
        if float(nota) >= 5:
            sortida.write(nom + "\n")
```

---

## Sessió S32 — Errors: try, except, else, finally, raise i sys.argv (19/04/2027)

### Tres tipus d'error

Durant tot el curs, als reptes de depuració, s'ha classificat cada bug com a error de sintaxi, d'execució o de lògica. Certiport ho pregunta directament (objectiu 5.1):

| Tipus | Quan es detecta | Exemple | Què es veu |
| :---- | :---- | :---- | :---- |
| **Sintaxi** | abans d'executar res | `if x > 3` (falten els `:`), sagnat incorrecte | `SyntaxError`, `IndentationError`: el programa **no arrenca** |
| **Execució** | mentre s'executa | `int("hola")`, `10 / 0`, `llista[99]` | una **excepció** atura el programa a la línia on passa |
| **Lògica** | no es detecta | `>` en lloc de `>=`, `"w"` en lloc de `"a"` | el programa acaba bé però el **resultat és incorrecte** |

- Només els errors d'**execució** es poden gestionar amb `try`/`except`. Un error de sintaxi impedeix que el programa comenci, i un error de lògica no genera cap excepció.

Excepcions que cal reconèixer:

| Excepció | Exemple que la provoca |
| :---- | :---- |
| `ValueError` | `int("3.5")`, `int("hola")`, `[1, 2].remove(5)` |
| `TypeError` | `"3" + 3`, `len(5)`, `f.write(42)` |
| `ZeroDivisionError` | `10 / 0`, `10 % 0` |
| `IndexError` | `[1, 2][5]`, `sys.argv[1]` sense arguments |
| `KeyError` | `{"a": 1}["b"]` |
| `NameError` | fer servir una variable que no existeix |
| `FileNotFoundError` | `open("no_existeix.txt")` |
| `AttributeError` | `"hola".push("!")` (mètode que no existeix) |

### `try` / `except` / `else` / `finally`

```python
try:
    numero = int(input("Número: "))
    resultat = 10 / numero
except ValueError:
    print("Això no és un número")
except ZeroDivisionError:
    print("No es pot dividir per zero")
else:
    print("Resultat:", resultat)    # només si NO hi ha hagut cap excepció
finally:
    print("Fi")                     # SEMPRE, hi hagi excepció o no
```

| Entrada | Output |
| :---- | :---- |
| `4` | `Resultat: 2.5` / `Fi` |
| `0` | `No es pot dividir per zero` / `Fi` |
| `abc` | `Això no és un número` / `Fi` |

- Quan es produeix l'excepció, la resta del `try` **no s'executa**: es salta directament a l'`except` que coincideix.
- Python prova els `except` **per ordre** i executa només el **primer** que coincideix.
- Un mateix `except` pot capturar diversos tipus amb una tupla: `except (ValueError, TypeError):`.
- `except ValueError as e:` guarda l'excepció a `e`; `print(e)` mostra el missatge (`invalid literal for int() with base 10: 'abc'`).
- `except Exception:` captura gairebé totes les excepcions, i `except:` (sense res) les captura totes. Si es posa **abans** d'un `except` concret, aquest ja no s'executarà mai. Cal evitar-los perquè amaguen errors inesperats, però cal reconèixer-los.
- Si cap `except` coincideix, el `finally` s'executa igualment i després el programa s'atura amb l'excepció.

### `raise`: llançar una excepció

- `raise` provoca una excepció a propòsit. Es fa servir quan una funció rep una dada que no pot acceptar: en lloc de retornar un valor estrany, avisa qui l'ha cridada.

```python
def valida_nota(nota):
    """Retorna nota si és entre 0 i 10; si no, llança ValueError."""
    if nota < 0 or nota > 10:
        raise ValueError("La nota ha de ser entre 0 i 10")
    return nota

try:
    valida_nota(12)
except ValueError as e:
    print("Error:", e)      # Error: La nota ha de ser entre 0 i 10
```

- Després del `raise`, la funció **s'atura** (com amb `return`), i l'excepció passa a qui l'ha cridada. Si ningú la captura, el programa s'atura.
- Dins d'un `except`, un `raise` sol (sense res més) torna a llançar la mateixa excepció: serveix per fer alguna cosa (p. ex. escriure un missatge) i deixar que l'error continuï.

### `sys` i arguments de línia de comandes

- `sys.argv` és una **llista de strings** amb els arguments amb què s'ha executat el programa. La posició `0` és sempre el nom del fitxer.

```python
# fitxer suma.py
import sys

print(sys.argv)
a = int(sys.argv[1])
b = int(sys.argv[2])
print(a + b)
```

```
$ python suma.py 3 4
['suma.py', '3', '4']
7
```

- Els arguments són sempre `str`: cal convertir-los (`int(sys.argv[1])`). Sense convertir, `sys.argv[1] + sys.argv[2]` dona `"34"`.
- `len(sys.argv)` diu quants n'hi ha (comptant el nom del fitxer). Si falta un argument, `sys.argv[1]` dona `IndexError`.
- `sys.exit()` atura el programa en aquell punt. És habitual després de comprovar els arguments:

```python
import sys

if len(sys.argv) != 3:
    print("Ús: python suma.py A B")
    sys.exit()
```

- A VSCode, els arguments es passen executant el programa des del terminal (`python suma.py 3 4`) o, per depurar-lo, afegint `"args": ["3", "4"]` a la configuració de `launch.json`.

### Depurar excepcions amb VSCode

- Al panell **Breakpoints** hi ha les opcions **Uncaught Exceptions** (activada per defecte: el depurador s'atura on es produeix una excepció que ningú captura) i **Raised Exceptions** (s'atura a **qualsevol** excepció, encara que després un `except` la capturi). La segona és útil per veure quina excepció es produeix realment dins d'un `try`.

### Exemples addicionals

```python
# L'ordre dels except: el primer que coincideix guanya
try:
    print(10 / 0)
except Exception:
    print("Error genèric")
except ZeroDivisionError:
    print("Divisió per zero")     # no s'arriba mai aquí
# Error genèric
```

```python
# La resta del try no s'executa
try:
    print("A")
    x = int("hola")
    print("B")
except ValueError:
    print("C")
print("D")
# A / C / D   (la B no surt)
```

```python
# Cap except coincideix: finally s'executa i el programa s'atura
try:
    llista = [1, 2]
    print(llista[5])
except ValueError:
    print("Valor")
finally:
    print("Fi")
# Fi
# IndexError: list index out of range
```

```python
# Validar amb raise i capturar a fora
def divideix(a, b):
    if b == 0:
        raise ZeroDivisionError("El divisor no pot ser 0")
    return a / b

for b in [2, 0]:
    try:
        print(divideix(10, b))
    except ZeroDivisionError as e:
        print(e)
# 5.0
# El divisor no pot ser 0
```

---

## Sessió S33 — Proves amb unittest + repàs integrador (26/04/2027)

### Per què fer proves automàtiques

- Fins ara, per comprovar una funció, l'executàvem i miràvem l'output. Una **prova unitària** és codi que crida una funció amb uns valors concrets i comprova **automàticament** que el resultat és l'esperat. Si demà es modifica la funció i s'espatlla, la prova ho detecta.
- `unittest` és el mòdul de la llibreria estàndard per fer proves (objectiu 5.3 de Certiport). No cal instal·lar res.

### Estructura d'un fitxer de proves

Es parteix d'un mòdul amb les funcions que es volen provar:

```python
# notes.py
def mitjana(notes):
    """Retorna la mitjana de la llista notes."""
    return sum(notes) / len(notes)

def aprovat(nota):
    """Retorna True si nota >= 5."""
    return nota >= 5
```

I es crea un altre fitxer, amb un nom que comenci per `test_`:

```python
# test_notes.py
import unittest
from notes import mitjana, aprovat

class TestNotes(unittest.TestCase):

    def test_mitjana(self):
        self.assertEqual(mitjana([4, 6, 8]), 6)

    def test_aprovat(self):
        self.assertTrue(aprovat(5))
        self.assertFalse(aprovat(4.9))

if __name__ == "__main__":
    unittest.main()
```

Aquest fitxer té una estructura fixa, que cal copiar tal qual:

- `class TestNotes(unittest.TestCase):` defineix una **classe**, un grup de proves. Les classes no formen part d'aquest curs: n'hi ha prou de saber que és la plantilla que exigeix `unittest`. El nom (`TestNotes`) el tries tu, però ha d'heretar de `unittest.TestCase` (el que hi ha entre parèntesis).
- Cada prova és una funció **sagnada dins de la classe**, amb un nom que **comença per `test_`** i amb el paràmetre `self`. Una funció que no comenci per `test_` **no s'executa** com a prova.
- Les comprovacions es fan amb els mètodes `self.assert...()`.
- `unittest.main()` executa totes les proves del fitxer.

### Mètodes d'assert

| Mètode | Passa si... | Exemple |
| :---- | :---- | :---- |
| `assertEqual(a, b)` | `a == b` | `self.assertEqual(mitjana([4, 6, 8]), 6)` |
| `assertNotEqual(a, b)` | `a != b` | `self.assertNotEqual(mitjana([4, 6]), 4)` |
| `assertTrue(x)` | `x` és cert | `self.assertTrue(aprovat(5))` |
| `assertFalse(x)` | `x` és fals | `self.assertFalse(aprovat(4.9))` |
| `assertIs(a, b)` | `a is b` (el mateix objecte) | `self.assertIs(aprovat(7), True)` |
| `assertIsNone(x)` | `x is None` | `self.assertIsNone(cerca([], 3))` |
| `assertIn(a, b)` | `a in b` | `self.assertIn(7, [3, 7, 5])` |
| `assertNotIn(a, b)` | `a not in b` | `self.assertNotIn(3, aprovats([3, 7]))` |
| `assertIsInstance(a, tipus)` | `a` és del tipus indicat | `self.assertIsInstance(mitjana([4, 6]), float)` |
| `assertRaises(Excepció)` | el codi llança l'excepció | vegeu a sota |

- `assertEqual(6.0, 6)` **passa**, perquè `6.0 == 6` és `True`. Per comprovar també el tipus cal `assertIsInstance`.
- `assertTrue(x)` passa amb qualsevol valor cert (`1`, `"hola"`, `[0]`), però `assertIs(x, True)` només passa si `x` és exactament `True`.
- Per comprovar que una funció llança una excepció (S32), es fa servir `assertRaises` amb `with`:

```python
    def test_valida_nota(self):
        with self.assertRaises(ValueError):
            valida_nota(11)        # la prova passa si aquesta línia llança ValueError
```

### Executar les proves i llegir el resultat

| Comanda | Què fa |
| :---- | :---- |
| `python test_notes.py` | executa el fitxer (gràcies a `unittest.main()`) |
| `python -m unittest test_notes` | executa les proves del mòdul `test_notes` |
| `python -m unittest -v test_notes` | igual, amb el nom i el resultat de cada prova (*verbose*) |
| `python -m unittest` | busca i executa tots els fitxers `test_*.py` de la carpeta |

- Cada prova es mostra amb un caràcter: `.` (ha passat), `F` (*failure*: un assert no s'ha complert) o `E` (*error*: s'ha produït una excepció inesperada dins la prova).

```
..F.
======================================================================
FAIL: test_mitjana (test_notes.TestNotes.test_mitjana)
----------------------------------------------------------------------
    self.assertEqual(mitjana([4, 6, 8]), 7)
AssertionError: 6.0 != 7

----------------------------------------------------------------------
Ran 4 tests in 0.000s

FAILED (failures=1)
```

- Quan totes passen, l'última línia és `OK`. Quan no, `FAILED (failures=1, errors=1)`, amb el detall de cada prova fallada: el valor obtingut, el valor esperat i la línia.
- Una prova que falla no vol dir sempre que la funció estigui malament: també pot ser que el valor esperat de la prova sigui incorrecte. Cal mirar tots dos.

### Repàs integrador per a la certificació

Els punts que més errors generen als tests del curs, agrupats per domini de Certiport:

- **1. Tipus i operadors:** `int("3.5")` dona `ValueError` però `int(3.5)` val `3`; `/` sempre retorna `float`; `//` i `%` amb negatius; prioritat d'operadors (`**` abans que `-` unari: `-2 ** 2` val `-4`); `is` vs `==`; slicing `[inici:fi:pas]`.
- **2. Control de flux:** quants blocs d'un `if`/`elif`/`else` s'executen; quantes voltes fa `range(a, b, pas)`; efecte de `break`, `continue` i `pass`; bucles niuats.
- **3. Entrada i sortida:** modes `r`/`w`/`a`; `read`/`readline`/`readlines`; `write` no afegeix `\n`; `.format()` i f-strings amb `:.2f`.
- **4. Documentació i funcions:** docstrings i `pydoc`; valors per defecte (i el paràmetre per defecte mutable); arguments per posició i per nom; una funció sense `return` retorna `None`.
- **5. Errors i proves:** tipus d'error; quin `except` s'executa; `else` i `finally`; `raise`; mètodes d'assert i com es llegeix el resultat d'`unittest`.
- **6. Mòduls:** formes d'importar; `ceil`/`floor`/`trunc` amb negatius; `randint` vs `randrange`; `weekday()` comença per 0; `os.path.exists` abans d'`os.remove`; `sys.argv` són strings.
- **Estratègia d'examen:** llegir el codi línia a línia com si fossis l'intèrpret (taula de traça), no "a ull"; a les preguntes de resposta múltiple, comprovar quantes opcions demanen; a les d'ordenar línies, començar pels `import` i les definicions, i acabar pel `print` o el `return`.

### Exemples addicionals

```python
# Una funció sense prefix test_ no s'executa
class TestExemple(unittest.TestCase):
    def test_suma(self):
        self.assertEqual(2 + 2, 4)

    def comprova_resta(self):          # no comença per test_: s'ignora
        self.assertEqual(5 - 2, 99)
# Ran 1 test ... OK
```

```python
# Error (E) i no fallada (F): l'excepció es produeix abans de l'assert
    def test_aprovats(self):
        resultat = aprovats(3)          # TypeError: 'int' object is not iterable
        self.assertIn(7, resultat)
# ERROR: test_aprovats
```

```python
# El paràmetre per defecte trampa: la llista es comparteix entre crides
def afegeix(item, llista=[]):
    llista.append(item)
    return llista

print(afegeix("a"))   # ['a']
print(afegeix("b"))   # ['a', 'b']   <-- la llista per defecte no es reinicialitza
```

```python
# Traça integradora: diccionari + bucle + condicional
inventari = {"poma": 5, "pera": 0, "kiwi": 3}
disponibles = []
for producte, unitats in inventari.items():
    if unitats > 0:
        disponibles.append(producte)
print(disponibles)   # ['poma', 'kiwi']
```
