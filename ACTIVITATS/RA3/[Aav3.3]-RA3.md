# Activitat 3.3 — Validacions, `continue` i bucles infinits

## Fitxa de l'activitat

| | |
| :--- | :--- |
| **Mòdul** | 0376. Implementació d'aplicacions web |
| **Resultat d'aprenentatge** | RA3.  Aplica bucles `while` per repetir instruccions de manera controlada. |
| **Tipus** | Activitat d'aprenentatge  |
| **Avaluació** | Nota de 0 a 100 |
| **Modalitat** | Individual |

## Objectiu

Aplicar `while` per validar dades d'entrada i distingir el comportament de `break` i `continue`.

## Avaluació

Aquesta activitat s'avalua **sobre 100**: l'enunciat val 35 punts i la depuració amb VSCode, 65 punts.

## Enunciat (35p)

Crea un fitxer `activitat_3_3.py`:

1. Escriu un bucle que demani una contrasenya per teclat fins que l'usuari introdueixi exactament
   `"python123"`. Mentre no l'encerti, mostra `"Contrasenya incorrecta"`.
2. Escriu un bucle `while` de l'1 al 10 que **no imprimeixi** els múltiples de 3 (usa `continue`) però
   sí la resta de números.
3. Sense executar-lo, digues quants intents com a màxim permet fer el codi següent abans d'acabar, i
   quin missatge final es mostrarà si l'usuari sempre falla. Comprova-ho executant-lo:
   ```python
   intents = 0
   encertat = False
   while intents < 3 and not encertat:
       resposta = input("Número secret (1-10): ")
       if resposta == "7":
           encertat = True
       intents += 1
   print("Encertat!" if encertat else "S'han acabat els intents")
   ```
4. Explica per escrit per què el codi següent és un bucle infinit i com el corregiries:
   ```python
   i = 0
   while i < 3:
       print(i)
       if i == 5:
           i += 1
   ```
5. Escriu l'esquelet d'un menú amb un `while` que demani una opció (`"a"`, `"b"` o `"s"` per sortir)
   fins que l'usuari escrigui `"s"`. L'opció `"b"` ha d'imprimir `"Has triat b"`; l'opció `"a"` encara
   no està feta: deixa-la amb `pass`. Executa'l i, en un comentari, explica què passa quan s'escriu
   `"a"` i quin error donaria el programa si traguessis el `pass` sense posar-hi res més.

## Depuració amb VSCode (65p)

El codi següent hauria de demanar un número entre l'1 i el 5 fins que l'usuari l'encerti, però **no
s'atura mai encara que l'usuari introdueixi el número correcte**:

```python
correcte = False
while not correcte:
    n = int(input("Endevina el número (1-5): "))
    if n == 3:
        correcte == True   
print("Endevinat!")
```

1. Obre'l a VSCode i posa un breakpoint just a la línia de l'`if`.
2. Executa amb el depurador, introdueix `3` quan et ho demani, i fes "step over" pas a pas mirant el
   valor de `correcte` a la finestra de Variables.
3. Comprova que `correcte` **no canvia mai** de valor, encara que la condició de l'`if` s'hagi complert.
4. Localitza l'operador mal escrit que causa el bug i corregeix-lo.
5. Explica en 2-3 línies la diferència entre l'operador que hi havia i el que calia fer servir.

## Com entregar-ho

Fitxer `.py` amb els 5 apartats i el fitxer de depuració corregit, més captura de pantalla del depurador
aturat a l'`if`, mostrant que `correcte` es queda a `False`.
