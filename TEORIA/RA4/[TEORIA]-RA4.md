# TEORIA — RA4. Aplica bucles `for` per recórrer seqüències i defineix funcions per resoldre problemes iteratius

Objectiu general: dominar el bucle `for` sobre `range()` i sobre seqüències (strings, llistes), combinar-lo amb acumuladors, cerques, `break`/`continue`/`pass` i bucles niuats, i definir funcions pròpies (`def`, `return`, paràmetres, valors per defecte, docstrings) per organitzar la solució. Cobreix els objectius 2.2 (iteració) i 4.1-4.2 (documentació i funcions) de l'examen IT Specialist – Python de Certiport.

---

## Sessió S14 — for I: concepte i range() (14/12/2026)

* Un bucle `for` recorre, **un per un i en ordre**, els elements d'una seqüència (o d'un objecte iterable). A diferència de `while`, **no cal portar tu mateix el comptador**: Python el gestiona internament.

```python
for lletra in "casa":
    print(lletra)
# c
# a
# s
# a
```

* `range()` no és una llista: és un **generador de nombres enters** que es crea sota demanda (és eficient en memòria). Té tres formes:
  * `range(stop)` → de `0` a `stop-1`. `range(5)` → `0,1,2,3,4` (5 valors, **mai inclou `stop`**).
  * `range(start, stop)` → de `start` a `stop-1`. `range(2, 6)` → `2,3,4,5`.
  * `range(start, stop, step)` → salta de `step` en `step`. `range(0, 10, 2)` → `0,2,4,6,8`. Si `step` és negatiu, compta cap enrere: `range(5, 0, -1)` → `5,4,3,2,1`.
* Nombre d'elements que genera `range(start, stop, step)`: `max(0, ceil((stop-start)/step))`. Detall important: `range(3, 3)` i `range(5, 2)` (sense step negatiu) **no generen cap valor** (0 iteracions), no donen error.
* `for i in range(len(llista))` és el patró clàssic per recórrer una llista **amb accés a l'índex** alhora:

```python
noms = ["Ana", "Bru", "Cia"]
for i in range(len(noms)):
    print(i, noms[i])
# 0 Ana
# 1 Bru
# 2 Cia
```

* `for...else`: la clàusula `else` d'un `for` s'executa **només si el bucle acaba sense `break`**. És poc habitual i no és als objectius de Certiport, però cal reconèixer-lo si apareix.

### Exemples addicionals

```python
# Cas normal: range amb els tres arguments i pas negatiu
for i in range(10, 0, -3):
    print(i)
# 10
# 7
# 4
# 1
```

```python
# Cas límit: range(3, 3) no genera cap valor -> el cos del for no s'executa mai
for i in range(3, 3):
    print(i)
print("bucle acabat")
# bucle acabat   (no s'imprimeix res més: 0 iteracions, però no és cap error)
```

```python
# Error típic: pensar que range(5) arriba fins al 5
for i in range(5):
    print(i)
# 0
# 1
# 2
# 3
# 4
# (mai apareix el 5! "stop" no s'inclou)
```

```python
# for...else: l'else s'executa perquè el bucle acaba SENSE break
for n in [2, 4, 6, 8]:
    if n % 2 != 0:
        print("Hi ha un senar!")
        break
else:
    print("Tots són parells")
# Tots són parells
```

---

## Sessió S15 — for II: sumatoris, comptadors, cerca i validació de dades (21/12/2026)

Quatre patrons que es repeteixen a tots els problemes amb `for`. Tots segueixen la mateixa idea:
una variable **inicialitzada abans** del bucle que es va actualitzant a cada volta.

* Patró **acumulador**: suma (o producte, o concatenació) de tots els elements.

```python
notes = [6, 8, 4, 9, 7]
suma = 0
for n in notes:
    suma += n          # equivalent a: suma = suma + n
print(suma)            # 34
print(suma / len(notes))   # mitjana: 6.8
```

* Patró **comptador condicional**: suma 1 només quan es compleix una condició.

```python
aprovats = 0
for n in notes:
    if n >= 5:
        aprovats += 1
print(aprovats)   # 4
```

* Patró **màxim / mínim**: guarda el més gran (o el més petit) vist fins ara. S'inicialitza amb el
  **primer element** de la llista, no amb `0`.

```python
maxim = notes[0]
for n in notes:
    if n > maxim:
        maxim = n
print(maxim)   # 9
```

* Patró **cerca amb bandera (flag)**: una variable booleana que comença a `False` i passa a `True`
  si es troba l'element.

```python
stock = ["teclat", "ratolí", "monitor"]
trobat = False
for article in stock:
    if article == "monitor":
        trobat = True
print(trobat)   # True
```

* Patró **validació**: comprovar que **tots** els elements compleixen una condició. La bandera
  comença a `True` i passa a `False` si algun element **no** la compleix.

```python
edats = [18, 20, 16, 22]
tots_majors = True
for e in edats:
    if e < 18:
        tots_majors = False
print(tots_majors)   # False
```

Detalls importants:

* Si no s'inicialitza l'acumulador abans del `for`, la primera volta dona `NameError`.
* `+=`, `-=`, `*=` són operadors d'assignació augmentada: `x += 1` és exactament `x = x + 1`.
* La divisió amb `/` sempre dona `float`, encara que sigui exacta: `10 / 2` → `5.0`.
* Python ja té funcions integrades que fan aquests patrons en una línia: `sum()`, `len()`, `min()`,
  `max()`, i l'operador `in` per a la cerca (`"monitor" in stock` → `True`). Cal saber escriure el
  patró amb `for` **i** reconèixer-ne l'equivalent curt.
* Un `for` sobre una seqüència sempre acaba (té un nombre finit d'elements): no hi ha risc de bucle
  infinit com amb `while`.

### Exemples addicionals

```python
# Acumulador amb una altra operació: el producte s'inicialitza a 1, no a 0
producte = 1
for n in [2, 3, 4]:
    producte *= n
print(producte)   # 24
```

```python
# Cas límit: sobre una llista buida el cos no s'executa i les variables es queden amb el valor inicial
suma = 0
tots_majors = True
for e in []:
    suma += e
    if e < 18:
        tots_majors = False
print(suma, tots_majors)   # 0 True
```

```python
# Error típic: oblidar inicialitzar l'acumulador
for n in [1, 2, 3]:
    total += n   # NameError: name 'total' is not defined
```

```python
# Error típic: inicialitzar el màxim a 0 quan tots els valors són negatius
temperatures = [-3, -7, -1, -5]
maxim = 0
for t in temperatures:
    if t > maxim:
        maxim = t
print(maxim)   # 0  -> INCORRECTE: el 0 no és a la llista. Amb maxim = temperatures[0] dona -1
```

```python
# L'acumulador també pot ser un string
frase = ""
for p in ["Hola", "món", "!"]:
    frase += p + " "
print(frase)   # 'Hola món ! '
```

```python
# Les funcions integrades fan el mateix que els patrons de dalt
notes = [6, 8, 4, 9, 7]
print(sum(notes), len(notes), min(notes), max(notes))   # 34 5 4 9
print(4 in notes, 10 in notes)                          # True False
```

---

## Sessió S16 — for III: transformació de strings i llistes amb for (28/12/2026)

* Recórrer un **string** amb `for` dona, un per un i en ordre, cada **caràcter** (un string d'una
  sola lletra). Recórrer una **llista** dona cada **element**, sigui del tipus que sigui.

```python
for c in "abc":
    print(c)        # a, b, c (una per línia)
for x in [10, "hola", True]:
    print(x)        # 10, hola, True
```

* Patró **construcció**: s'inicialitza un resultat buit (`""` o `[]`) **abans** del `for` i a cada
  volta s'hi afegeix un element, transformat o no.

```python
text = "Python"
majuscules = ""
for c in text:
    majuscules += c.upper()
print(majuscules)   # PYTHON

paraules = ["sol", "cotxe", "mar"]
longituds = []
for p in paraules:
    longituds.append(len(p))
print(longituds)    # [3, 5, 3]
```

* Patró **filtratge**: com la construcció, però només s'afegeixen els elements que compleixen una
  condició.

```python
paraules = ["sol", "cotxe", "mar", "casa"]
llargues = []
for p in paraules:
    if len(p) > 3:
        llargues.append(p)
print(llargues)     # ['cotxe', 'casa']
```

* L'**ordre** de la concatenació importa: `resultat + c` afegeix al final; `c + resultat` afegeix al
  davant, i per tant **inverteix** el text.

```python
invers = ""
for c in "gat":
    invers = c + invers     # "g" -> "ag" -> "tag"
print(invers)               # tag  (el mateix que "gat"[::-1])
```

* Recórrer per **posició** amb `range(len(...))`: quan cal saber l'índex de cada element, no només
  el seu valor.

```python
text = "Python"
for i in range(len(text)):
    print(i, text[i])       # 0 P, 1 y, 2 t, 3 h, 4 o, 5 n
```

Detalls importants:

* Els **strings són immutables**: `text[0] = "p"` dona `TypeError`. Per "canviar-ne" un caràcter
  cal construir-ne un de nou: `"p" + text[1:]`.
* Les **llistes sí que són mutables**: `llista[0] = 5` funciona.
* `"sep".join(llista)` uneix una llista de strings en un sol string: és el pas contrari a recórrer
  un string caràcter a caràcter. Tots els elements han de ser strings (`"".join([1, 2])` dona
  `TypeError`).
* Si el resultat buit s'inicialitza **dins** del `for` en lloc d'abans, es torna a buidar a cada
  volta i al final només hi queda l'últim element.

### Exemples addicionals

```python
# Cas límit: recórrer un string buit -> el cos del for no s'executa mai
compte = 0
for c in "":
    compte += 1
print(compte)   # 0
```

```python
# Error típic: modificar un string per índex
text = "gat"
text[0] = "m"   # TypeError: 'str' object does not support item assignment
text = "m" + text[1:]
print(text)     # mat
```

```python
# Error típic: inicialitzar el resultat dins del bucle
for c in "hola":
    resultat = ""
    resultat += c.upper()
print(resultat)   # A  (només l'última lletra)
```

```python
# Construcció amb range(len()): només els caràcters de les posicions parelles
text = "Programa"
parells = ""
for i in range(len(text)):
    if i % 2 == 0:
        parells += text[i]
print(parells)          # Porm
print(text[::2])        # Porm  (el mateix amb slicing)
```

```python
# .join() amb diferents separadors
lletres = ["p", "y", "t", "h", "o", "n"]
print("".join(lletres))    # python
print("-".join(lletres))   # p-y-t-h-o-n
```

---

## Sessió S17 — for IV: break, continue, pass i bucles niuats (04/01/2027)

* `break` **atura completament** el bucle: surt immediatament, sense acabar la volta actual ni fer
  cap volta més.
* `continue` **salta només la resta del cos** d'aquesta volta i passa a la següent iteració. El
  bucle no s'atura.

```python
for n in range(1, 6):
    if n == 3:
        continue
    if n == 5:
        break
    print(n)
# 1
# 2
# 4
```

Amb `n = 3`, el `continue` salta el `print` d'aquella volta (per això no surt el 3). Amb `n = 5`, el
`break` para el bucle abans d'arribar al `print` (per això tampoc surt el 5).

* `pass` **no fa res**. Serveix per escriure un bloc que Python exigeix però que encara no té
  contingut (un `if`, un `for`, i més endavant una funció). Sense `pass`, un bloc buit dona
  `IndentationError`.

```python
for n in [1, -2, 3]:
    if n < 0:
        pass          # pendent: decidir què fem amb els negatius
    print(n)
# 1
# -2
# 3
```

* Diferència clau entre `pass` i `continue`: `pass` no salta res, el codi que hi ha a sota s'executa
  igualment (per això surt el `-2`). Amb `continue` en lloc de `pass`, el `-2` **no** sortiria.
* **Condicions compostes** dins del bucle: es poden combinar amb `and`, `or` i `not`, igual que en
  qualsevol `if`.

```python
for n in range(1, 16):
    if n % 3 == 0 and n % 2 != 0:
        print(n)      # 3, 9, 15 (múltiples de 3 i senars)
```

* **Bucles niuats**: un `for` dins d'un altre `for`. El bucle intern fa **totes** les seves voltes
  per cada volta del bucle extern.

```python
for i in range(2):
    for j in range(3):
        print(i, j)
# 0 0
# 0 1
# 0 2
# 1 0
# 1 1
# 1 2
```

Total de voltes del bucle intern: 2 × 3 = 6.

* `break` i `continue` dins d'un bucle niuat **només afecten el bucle més intern** on estan escrits;
  el bucle extern continua normalment.

* **Depurar bucles niuats amb VSCode.** Quan un `break` o un `continue` no fa el que esperes, posa
  un breakpoint dins del bucle intern i fes **Step Over** (F10) línia a línia. Afegeix `i` i `j` al
  panell **Watch**: veuràs exactament a quina combinació es talla el bucle i que el `break` només
  surt del bucle intern. Vegeu `GUIES/Com_Debugar_amb_VSCode.md`.

### Exemples addicionals

```python
# break dins d'un bucle niuat: només atura el bucle INTERN, l'extern continua
for i in range(3):
    for j in range(3):
        if j == 1:
            break
        print(i, j)
# 0 0
# 1 0
# 2 0
```

```python
# continue dins d'un bucle niuat: només salta la volta del bucle INTERN
for i in range(2):
    for j in range(3):
        if j == 1:
            continue
        print(i, j)
# 0 0
# 0 2
# 1 0
# 1 2
```

```python
# Error típic: un bloc buit sense pass
for n in range(3):
    if n == 1:
    print(n)
# IndentationError: expected an indented block after 'if' statement
```

```python
# pass com a cos d'un bucle: el bucle fa les voltes però no fa res
for n in range(1000):
    pass
print(n)   # 999  (la variable del for es queda amb l'últim valor)
```

```python
# Error típic: creure que UN break atura els dos bucles niuats
# Per aturar-los tots dos cal una bandera
trobat = False
for i in range(3):
    for j in range(3):
        if i == 1 and j == 1:
            trobat = True
            break
    if trobat:
        break
print(i, j)   # 1 1
```

---

## Sessió S18 — Funcions I: def, return, paràmetres i signatures de crida (11/01/2027)

* Una **funció** és un bloc de codi amb nom que es pot executar (cridar) tantes vegades com calgui.
  Es defineix amb `def`, el nom, els **paràmetres** entre parèntesis i dos punts. El cos va sagnat.

```python
def saluda(nom):
    print("Hola,", nom)

saluda("Anna")    # Hola, Anna
saluda("Pau")     # Hola, Pau
```

* Definir una funció **no l'executa**: el cos només s'executa quan es crida. Una funció s'ha de
  definir **abans** de cridar-la; si es crida abans, dona `NameError`.
* Els **paràmetres** són els noms de la definició (`nom`); els **arguments** són els valors que es
  passen en cridar-la (`"Anna"`).
* `return` **retorna un valor** a qui ha cridat la funció i **acaba la funció** en aquell moment:
  el que hi ha després d'un `return` executat ja no s'executa.

```python
def area_rectangle(base, altura):
    return base * altura

a = area_rectangle(4, 3)
print(a)                       # 12
print(area_rectangle(2, 5) + 1)  # 11  (el valor retornat es pot fer servir en una expressió)
```

* **`print` no és `return`**: `print` mostra un valor per pantalla; `return` el torna perquè es pugui
  guardar o fer-lo servir. Una funció sense `return` (o amb `return` sol) retorna **`None`**.

```python
def doble_print(x):
    print(x * 2)

def doble_return(x):
    return x * 2

r1 = doble_print(5)     # mostra 10
r2 = doble_return(5)    # no mostra res
print(r1, r2)           # None 10
```

* **Funcions amb bucles**: és el cas més habitual. El `return` va **després** del `for` (al nivell
  de sagnat de la funció), no a dins.

```python
def suma_llista(numeros):
    total = 0
    for n in numeros:
        total += n
    return total

print(suma_llista([3, 5, 2]))   # 10
```

* **Signatures de crida.** Els arguments es poden passar de dues maneres:
  * **Posicionals**: per ordre, el primer argument va al primer paràmetre, etc.
  * **Per nom** (*keyword arguments*): `nom_parametre=valor`. Aleshores l'ordre no importa.

```python
def preu_final(preu, descompte):
    return preu - preu * descompte / 100

print(preu_final(50, 10))                    # 45.0  (posicionals)
print(preu_final(preu=50, descompte=10))     # 45.0  (per nom)
print(preu_final(descompte=10, preu=50))     # 45.0  (per nom, en un altre ordre)
print(preu_final(50, descompte=10))          # 45.0  (barrejats: primer els posicionals)
```

Detalls importants:

* Si es barregen, els **posicionals han d'anar primer**: `preu_final(descompte=10, 50)` dona
  `SyntaxError: positional argument follows keyword argument`.
* El nombre d'arguments ha de coincidir amb el de paràmetres: `preu_final(50)` dona `TypeError`
  (falta un argument) i `preu_final(50, 10, 5)` també (en sobra un).
* Les variables creades dins d'una funció (incloent-hi els paràmetres) són **locals**: només existeixen
  mentre la funció s'executa. Fora de la funció donen `NameError`.

* **Depurar funcions amb VSCode.** Amb un breakpoint a la línia que **crida** la funció, **Step
  Into** (F11) entra dins de la funció i el panell **Variables** mostra quin valor ha rebut cada
  paràmetre (molt útil per detectar arguments posicionals en l'ordre equivocat). **Step Out**
  (Maj+F11) acaba la funció i torna a la línia que l'ha cridat, on es pot veure el valor retornat.
  Vegeu `GUIES/Com_Debugar_amb_VSCode.md`.

### Exemples addicionals

```python
# return acaba la funció: el print no s'executa mai
def prova():
    return 1
    print("mai")

print(prova())   # 1
```

```python
# Una funció pot tenir diversos return; només se n'executa un
def signe(n):
    if n > 0:
        return "positiu"
    elif n < 0:
        return "negatiu"
    return "zero"

print(signe(5), signe(-2), signe(0))   # positiu negatiu zero
```

```python
# Error típic: return dins del for -> retorna a la primera volta
def suma_malament(numeros):
    total = 0
    for n in numeros:
        total += n
        return total

print(suma_malament([3, 5, 2]))   # 3
```

```python
# Error típic: cridar amb un nombre d'arguments incorrecte
def area_rectangle(base, altura):
    return base * altura

area_rectangle(4)
# TypeError: area_rectangle() missing 1 required positional argument: 'altura'
```

```python
# Les variables locals no existeixen fora de la funció
def calcula():
    resultat = 42
    return resultat

calcula()
print(resultat)   # NameError: name 'resultat' is not defined
```

```python
# Una funció sense paràmetres també porta parèntesis, tant en la definició com en la crida
def linia():
    print("----------")

linia()   # ----------
linia     # no fa res: sense parèntesis no es crida la funció
```

---

## Sessió S19 — Funcions II: valors per defecte, pass, comentaris i docstrings (18/01/2027)

* **Valors per defecte**: un paràmetre pot tenir un valor que s'utilitza si en la crida no se li
  passa cap argument. S'escriu `parametre=valor` a la definició.

```python
def saluda(nom, salutacio="Hola"):
    print(salutacio + ", " + nom)

saluda("Anna")                       # Hola, Anna
saluda("Pau", "Bon dia")             # Bon dia, Pau
saluda("Joan", salutacio="Adéu")     # Adéu, Joan
```

* Amb diversos valors per defecte, els arguments per nom permeten **saltar-se'n** algun i canviar
  només el que interessa:

```python
def preu_final(preu, descompte=0, iva=21):
    amb_descompte = preu - preu * descompte / 100
    return amb_descompte + amb_descompte * iva / 100

print(preu_final(100))            # 121.0  (descompte 0, IVA 21)
print(preu_final(100, 10))        # 108.9  (descompte 10, IVA 21)
print(preu_final(100, iva=10))    # 110.0  (descompte 0, IVA 10)
```

* Els paràmetres **amb** valor per defecte han d'anar **després** dels que no en tenen:
  `def f(a=1, b):` dona `SyntaxError` (`parameter without a default follows parameter with a default`;
  en versions de Python anteriors a la 3.12, `non-default argument follows default argument`).
* **`pass` en funcions**: una funció ha de tenir com a mínim una instrucció al cos. `pass` permet
  definir-la abans d'escriure-la (per exemple, per fer l'esquelet d'un programa). Una funció amb
  només `pass` retorna `None`.

```python
def mitjana(notes):
    pass          # pendent d'implementar

print(mitjana([5, 7]))   # None
```

* **Comentaris**: comencen amb `#` i Python els ignora fins al final de la línia. Poden anar en una
  línia sola o al final d'una instrucció. Serveixen per explicar el **perquè** d'una part del codi,
  no per repetir el que ja diu el codi.

```python
# Calculem l'IVA per separat perquè el tiquet el mostra en una línia pròpia
iva = preu * 21 / 100   # 21 %: tipus general
```

* **Docstrings**: un string entre triples cometes (`"""..."""`) escrit com a **primera instrucció**
  del cos d'una funció. Documenta què fa la funció, què rep i què retorna. A diferència d'un
  comentari, **no s'ignora**: queda guardat a la funció i es pot consultar amb `help()` o amb
  l'atribut `__doc__`.

```python
def area_rectangle(base, altura):
    """Retorna l'àrea d'un rectangle.

    base: amplada del rectangle.
    altura: alçada del rectangle.
    """
    return base * altura

print(area_rectangle.__doc__)   # mostra el docstring
help(area_rectangle)            # mostra la signatura i el docstring
```

Detalls importants:

* El docstring ha de ser la **primera** instrucció de la funció. Si hi ha codi abans, l'string ja no
  és un docstring i `__doc__` val `None`.
* La primera línia del docstring és un resum breu; si cal més explicació, es deixa una línia en
  blanc i es continua.
* El sagnat forma part de la sintaxi: el docstring, el `pass` i la resta del cos han d'estar sagnats
  al mateix nivell. A la RA7 es veurà com generar documentació de tot un fitxer amb `pydoc` a partir
  dels docstrings.

### Exemples addicionals

```python
# Un valor per defecte es pot substituir per posició o per nom
def potencia(base, exponent=2):
    return base ** exponent

print(potencia(5))               # 25
print(potencia(2, 3))            # 8
print(potencia(exponent=3, base=2))  # 8
```

```python
# Error típic: paràmetre sense valor per defecte després d'un que en té
def f(a=1, b):
    return a + b
# SyntaxError: parameter without a default follows parameter with a default
```

```python
# Esquelet d'un programa amb pass: s'executa sense errors abans d'implementar res
def llegeix_notes():
    """Demana les notes a l'usuari i les retorna en una llista."""
    pass

def mostra_informe(notes):
    """Imprimeix la mitjana i el nombre d'aprovats."""
    pass

notes = llegeix_notes()
mostra_informe(notes)   # no fa res, però tampoc no dona error
```

```python
# Una funció amb docstring i sense cap instrucció més també és vàlida (el docstring ja és una instrucció)
def pendent():
    """Encara per fer."""

print(pendent())   # None
```

```python
# Si el string no és la primera instrucció, no és un docstring
def malament(x):
    x = x + 1
    """Això no és un docstring."""
    return x

print(malament.__doc__)   # None
```

```python
# Compte amb les llistes com a valor per defecte: la llista es crea UN sol cop i es comparteix
def afegeix(element, llista=[]):
    llista.append(element)
    return llista

print(afegeix(1))   # [1]
print(afegeix(2))   # [1, 2]  (no [2]: és la mateixa llista de la crida anterior)
# Solució habitual: llista=None i, a dins, "if llista is None: llista = []"
```

---

## Sessió S20 — Problemes integradors: for + funcions + strings (25/01/2027)

Sessió de consolidació: no hi ha cap concepte nou. Es combinen els patrons de recorregut (S15-S16),
`break`/`continue` (S17) i les funcions (S18-S19) per resoldre problemes de diverses línies, i es
practica **llegir** codi d'aquest tipus, que és el que demana l'examen.

* **Dividir el problema en funcions petites.** Cada funció fa una sola cosa i fa servir un sol patró.
  Les funcions es poden cridar des d'altres funcions.

```python
def es_vocal(c):
    """Retorna True si c és una vocal (majúscula o minúscula)."""
    return c.lower() in "aeiou"

def compta_vocals(text):
    """Retorna quantes vocals té text."""
    compte = 0
    for c in text:
        if es_vocal(c):
            compte += 1
    return compte

print(compta_vocals("Programar"))   # 3
```

* Cada funció es pot **provar per separat** abans de fer-la servir en una altra:
  `print(es_vocal("E"), es_vocal("x"))` → `True False`.
* **Retornar a mig bucle.** Per trobar el primer element que compleix una condició, el `return`
  dins del `for` és correcte (a diferència del bug de la S18), perquè l'objectiu és sortir en
  trobar-lo. El `return` final, després del `for`, cobreix el cas que no se'n trobi cap.

```python
def primer_parell(numeros):
    """Retorna el primer número parell de la llista, o None si no n'hi ha cap."""
    for n in numeros:
        if n % 2 == 0:
            return n
    return None

print(primer_parell([7, 9, 4, 11, 2]))   # 4
print(primer_parell([3, 5]))             # None
```

* **for + strings amb paraules.** `.split()` separa una frase en una llista de paraules; recorrent-la
  es poden comptar o filtrar paraules senceres.

```python
def compta_paraula(frase, paraula):
    """Retorna quantes vegades apareix paraula, com a paraula sencera, dins de frase."""
    compte = 0
    for p in frase.split():
        if p == paraula:
            compte += 1
    return compte

frase = "el sol i la solitud"
print(compta_paraula(frase, "sol"))   # 1
print(frase.count("sol"))             # 2  (.count també troba el "sol" de "solitud")
```

* **Taula de traça.** Quan un fragment té més de 4 o 5 línies dins del bucle, cal fer una taula a mà
  amb una columna per a cada variable i una fila per volta. Exemple:

```python
def suma_senars_fins(numeros, limit):
    total = 0
    for n in numeros:
        if n % 2 == 0:
            continue
        if n > limit:
            break
        total += n
    return total

print(suma_senars_fins([1, 2, 3, 4, 5, 9, 7], 6))   # 9
```

| `n` | `n % 2 == 0` | `n > limit` | Què passa | `total` |
|---|---|---|---|---|
| 1 | No | No | suma | 1 |
| 2 | Sí | — | `continue` | 1 |
| 3 | No | No | suma | 4 |
| 4 | Sí | — | `continue` | 4 |
| 5 | No | No | suma | 9 |
| 9 | No | Sí | `break` | 9 |

El 7 no es processa mai: el `break` ja ha acabat el bucle.

* **Errors freqüents** de tot el RA4, per revisar abans de l'examen:
  * acumulador sense inicialitzar o inicialitzat dins del bucle;
  * màxim o mínim inicialitzats a `0` en lloc del primer element;
  * confondre `break`, `continue` i `pass`;
  * `range(stop)` no inclou `stop`;
  * `return` dins del `for` quan s'havia de recórrer tota la llista;
  * fer `print` en una funció que hauria de fer `return` (la crida retorna `None`);
  * passar arguments posicionals en un ordre diferent del de la definició.

### Exemples addicionals

```python
# Funció que fa servir una altra funció: palíndrom ignorant majúscules i espais
def inverteix(text):
    """Retorna text invertit."""
    resultat = ""
    for c in text:
        resultat = c + resultat
    return resultat

def es_palindrom(text):
    """Retorna True si text es llegeix igual en tots dos sentits (sense espais ni majúscules)."""
    net = text.lower().replace(" ", "")
    return net == inverteix(net)

print(es_palindrom("radar"), es_palindrom("Anita lava la tina"), es_palindrom("Python"))
# True True False
```

```python
# Construir una llista amb una funció i un valor per defecte
def multiples(fins, de=3):
    """Retorna la llista dels múltiples de 'de' entre 1 i fins (inclòs)."""
    resultat = []
    for n in range(1, fins + 1):
        if n % de == 0:
            resultat.append(n)
    return resultat

print(multiples(10))         # [3, 6, 9]
print(multiples(10, de=4))   # [4, 8]
```

```python
# Paraula més llarga d'una frase: patró màxim aplicat a paraules
def paraula_mes_llarga(frase):
    """Retorna la paraula més llarga de frase (la primera, si n'hi ha d'empatades)."""
    paraules = frase.split()
    millor = paraules[0]
    for p in paraules:
        if len(p) > len(millor):
            millor = p
    return millor

print(paraula_mes_llarga("el bucle for recorre seqüències"))   # seqüències
```

```python
# Error típic: no tenir en compte les majúscules en comparar caràcters
compte = 0
for lletra in "Elefant":
    if lletra in "aeiou":
        compte += 1
print(compte)   # 2  (la "E" majúscula no compta; amb lletra.lower() en dona 3)
```
