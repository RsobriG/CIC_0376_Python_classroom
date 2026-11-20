# Activitat 7.3 — Errors i excepcions: try, except, else, finally, raise i sys.argv

## Fitxa de l'activitat

| | |
| :--- | :--- |
| **Mòdul** | 0376. Implementació d'aplicacions web |
| **Resultat d'aprenentatge** | RA7. Utilitza mòduls de la llibreria estàndard, treballa amb fitxers, gestiona errors, prova el codi i es prepara per a la certificació IT Specialist – Python de Certiport. |
| **Tipus** | Activitat d'aprenentatge  |
| **Avaluació** | Apte / No Apte |
| **Modalitat** | Individual |

## Objectiu

Classificar errors de sintaxi, d'execució i de lògica, gestionar excepcions amb `try`/`except`/`else`/`finally`, llançar-ne amb `raise` i fer un programa que rebi dades per la línia de comandes amb `sys.argv`.

## Avaluació

Aquesta activitat s'avalua amb APTE / NO APTE.

## Enunciat

1. **Classificar errors.** Per a cada fragment, escriu en un comentari si és un error de **sintaxi**, d'**execució** o de **lògica**, i, si és d'execució, quina excepció dona. Comprova-ho executant-los un a un.

   ```python
   # a)
   notes = [7, 5, 9]
   print(notes[3])

   # b)
   for n in [7, 5, 9]
       print(n)

   # c) hauria de comptar els aprovats (>= 5): n'hi ha 3
   aprovats = 0
   for n in [7, 5, 9]:
       if n > 5:
           aprovats += 1
   print(aprovats)

   # d)
   edat = "17"
   print(edat + 1)
   ```

2. **Predicció.** **Sense executar-lo**, escriu què imprimeix aquest codi amb `valor = "8"`, `valor = "0"` i `valor = "hola"`. Després comprova-ho.

   ```python
   try:
       print("Inici")
       x = 40 / int(valor)
   except ValueError:
       print("No és un número")
   except ZeroDivisionError:
       print("Divisió per zero")
   else:
       print("Resultat", x)
   finally:
       print("Fi")
   ```

3. **`raise`.** Defineix `valida_nota(nota)`, que llanci `ValueError("La nota ha de ser entre 0 i 10")` si la nota no és entre 0 i 10, i que la retorni si és correcta. Després recorre la llista `[7, 12, 4.5, -1]` i, per a cada nota, crida `valida_nota` dins d'un `try`: si és vàlida, imprimeix-la; si no, imprimeix el missatge de l'excepció amb `except ValueError as e`.

4. **Fitxer que potser no existeix.** Defineix `llegeix_linies(ruta)`, que retorni la llista de línies del fitxer, o una llista buida (`[]`) i el missatge `"No existeix: <ruta>"` si el fitxer no existeix. Fes-ho amb `try`/`except` (no amb `os.path.exists`). Prova-la amb `alumnes.txt` de l'Aav7.2 i amb `no_existeix.txt`.

5. **`sys.argv`.** Crea un programa `divideix.py` que rebi dos números per la línia de comandes i n'imprimeixi la divisió:

   ```
   $ python divideix.py 10 4
   10 / 4 = 2.5
   ```

   El programa no s'ha d'aturar mai amb una excepció. Ha de mostrar un missatge diferent per a cada cas: si falten arguments (`IndexError`), si algun no és un número (`ValueError`) i si el segon és `0` (`ZeroDivisionError`). Amb un `else`, imprimeix el resultat, i amb un `finally`, imprimeix `"Fi del càlcul"`. Executa'l des del terminal amb `10 4`, sense arguments, amb `10 a` i amb `10 0`, i copia els quatre outputs en un comentari.

## Depuració amb VSCode

Aquest codi hauria d'imprimir `"Divisió per zero"`, però imprimeix `"Error desconegut"`:

```python
def calcula(a, b):
    try:
        return a / b
    except Exception:
        print("Error desconegut")
    except ZeroDivisionError:
        print("Divisió per zero")

calcula(10, 0)
```

1. Al panell **Breakpoints**, activa **Raised Exceptions** i executa amb F5. Quina excepció atura el depurador i a quina línia?
2. Continua amb **step over** (F10) i observa per quin `except` entra.
3. Corregeix el bug i explica per escrit (2-3 línies) la causa. És un error de sintaxi, d'execució o de lògica?

## Com entregar-ho

El fitxer `activitat_7_3.py` (exercicis 1-4 amb els comentaris), el fitxer `divideix.py` amb els quatre outputs en un comentari, el codi de depuració corregit, i una captura del depurador aturat per l'opció Raised Exceptions.
