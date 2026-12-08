# Activitat 2.3 — Mètodes de strings i validacions

## Fitxa de l'activitat

| | |
| :--- | :--- |
| **Mòdul** | 0376. Implementació d'aplicacions web |
| **Resultat d'aprenentatge** | RA2. Aplica estructures condicionals i treballa amb cadenes de text (strings). |
| **Tipus** | Activitat d'aprenentatge  |
| **Avaluació** | Nota de 0 a 100 |
| **Modalitat** | Individual |

## Objectiu

Practicar els mètodes bàsics de strings (`upper`, `lower`, `strip`, `split`, `replace`, `find`, `in`) combinats amb condicionals per fer petites validacions de text.

## Activitat 1: Enunciat (35p)

1. Donat `email = "  Usuari@Exemple.COM  "`:
   - Neteja els espais sobrants i converteix-lo tot a minúscules en una variable nova `email_net`.
   - Comprova si conté el caràcter `"@"` i imprimeix `"Format probablement vàlid"` o `"Format invàlid"` en conseqüència.
   - Compta quantes vegades apareix `"@"` amb `.count("@")` i imprimeix `"Vàlid"` només si n'hi ha exactament 1.

2. Donada la frase `frase = "El gat menja peix i el gos menja pinso"`:
   - Divideix-la en paraules amb `.split()` i imprimeix quantes paraules té amb `len()`.
   - Substitueix totes les aparicions de `"menja"` per `"mengen"` amb `.replace()` i imprimeix el resultat.
   - Troba la posició (índex) on comença la paraula `"peix"` amb `.find()`.

3. Escriu un programa que demani a l'usuari una paraula (`input()`) i imprimeixi `"És un palíndrom"` si la paraula (en minúscules) és igual al seu revers, o `"No és un palíndrom"` en cas contrari. Prova-ho amb `"reconeixer"` i amb `"anilina"`.

4. Sense executar-ho, digues què retorna `"Hola Món".find("xyz")` i per què **no** és un bon costum fer `if "Hola".find("x"):` per comprovar si `"x"` hi és (pista: pensa en quin valor booleà té `-1`).

## Activitat 2: Depuració amb VSCode (65p)

Aquest codi hauria de comprovar si una contrasenya conté un espai i, si no en té cap, dir que és vàlida. Però amb `"Contra senya123"`, que **sí** té un espai, diu que és vàlida:

```python
password = "Contra senya123"
if password.find(" "):
    print("Vàlida: no conté espais")
else:
    print("Invàlida: conté espais")
```

1. Posa un breakpoint a la línia del `if` i executa el depurador.
2. Mira, a la finestra de variables (o al "Debug Console" escrivint `password.find(" ")`), quin valor retorna realment `.find(" ")` amb aquesta contrasenya.
3. Canvia la contrasenya per `"Contrasenya123"` (sense espais) i torna a mirar el valor de `password.find(" ")`. Identifica per què el codi diu «Vàlida» en tots dos casos: quins valors de `.find()` es comporten com a "veritat" (`True`) dins de l'`if` i quin com a "fals" (`False`)? Què passaria amb `" Contrasenya123"` (espai al principi)?
4. Corregeix el codi (canviant la condició per una comparació explícita, p. ex. amb `-1` o amb `in`), comprova que dona el resultat correcte amb les tres contrasenyes i explica en 2-3 línies la causa del bug.

## Com entregar-ho

**Enllaç del teu repositori al moodle**. En aquest repositori ha d'haver-hi el/s fitxer/s `.py` amb els 4 exercicis i el codi corregit, més una captura del "Debug Console" de VSCode mostrant el valor retornat per `password.find(" ")`.
