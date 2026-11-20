# Activitat 7.4 — Proves amb unittest + simulacre parcial Certiport

## Fitxa de l'activitat

| | |
| :--- | :--- |
| **Mòdul** | 0376. Implementació d'aplicacions web |
| **Resultat d'aprenentatge** | RA7. Utilitza mòduls de la llibreria estàndard, treballa amb fitxers, gestiona errors, prova el codi i es prepara per a la certificació IT Specialist – Python de Certiport. |
| **Tipus** | Activitat d'aprenentatge  |
| **Avaluació** | Nota de 0 a 100 |
| **Modalitat** | Individual |

## Objectiu

Escriure i executar proves unitàries amb `unittest` per trobar errors en un mòdul, i practicar l'examen de certificació amb un simulacre parcial cronometrat en format Certiport.

## Avaluació

Aquesta activitat s'avalua **sobre 100**. Els punts de cada apartat són entre parèntesis.

## Part 1 — Proves amb `unittest` (45 punts)

Copia aquest mòdul en un fitxer `notes.py`. **No el modifiquis fins a l'exercici 4.**

```python
"""Funcions per treballar amb les notes d'un grup."""

def mitjana(notes):
    """Retorna la mitjana de la llista notes."""
    return sum(notes) / len(notes)

def aprovat(nota):
    """Retorna True si nota és 5 o més."""
    return nota > 5

def aprovats(notes):
    """Retorna una llista nova amb les notes aprovades."""
    resultat = []
    for n in notes:
        if aprovat(n):
            resultat.append(n)
    return resultat

def millor_nota(notes):
    """Retorna la nota més alta, o None si la llista és buida."""
    if len(notes) == 0:
        return None
    millor = notes[0]
    for n in notes:
        if n > millor:
            millor = n
    return millor

def valida_nota(nota):
    """Retorna nota si és entre 0 i 10; si no, llança ValueError."""
    if nota < 0 or nota > 10:
        raise ValueError("La nota ha de ser entre 0 i 10")
    return nota
```

1. **Fitxer de proves (25 punts).** Crea `test_notes.py` amb una classe `TestNotes(unittest.TestCase)` i **almenys una prova per a cada funció** (5 proves com a mínim). Entre totes, has de fer servir aquests mètodes: `assertEqual`, `assertTrue`, `assertFalse`, `assertIn`, `assertIsInstance`, `assertIsNone` i `assertRaises`. Els valors esperats els has de calcular tu, a partir del docstring de cada funció, **no** executant la funció.

2. **Executar (5 punts).** Executa les proves amb `python -m unittest -v test_notes` i copia l'output en un comentari al final de `test_notes.py`.

3. **Interpretar (5 punts).** Si alguna prova falla, explica en un comentari quina és, quin valor esperava i quin ha obtingut, i si l'error és a la funció o a la prova. (Pista: llegeix bé el docstring de cada funció.)

4. **Corregir (10 punts).** Corregeix `notes.py`, torna a executar les proves fins que l'última línia sigui `OK`, i afegeix una prova nova per a `aprovats` amb `assertNotIn`, que comprovi que les notes suspeses no surten a la llista.

## Part 2 — Simulacre parcial (35 punts)

Temps: **15 minuts**, sense apunts ni ordinador. Cada pregunta val 3,5 punts. A les preguntes de resposta múltiple i de Sí/No, cal encertar-ho tot per tenir els punts.

**1.** *(Resposta única)* Quin és l'output d'aquest codi?

    x = 7
    print(x // 2, x % 2, x / 2)

    A) 3 1 3.5
    B) 3.5 1 3.5
    C) 3 1 3
    D) 4 1 3.5

**Resposta:____**

**2.** *(Sí/No)* Per a cada afirmació, respon Sí si és certa o No si és falsa.

    a) range(1, 10, 3) genera 1, 4 i 7
    b) [1, 2, 3][-1] val 3
    c) "Python"[1:3] val "Pyt"

**Resposta: a)____ b)____ c)____**

**3.** *(Resposta única)* Quin és l'output d'aquest codi?

    nota = 7
    if nota >= 5:
        print("A")
    elif nota >= 7:
        print("B")
    else:
        print("C")

    A) A
    B) B
    C) A i B
    D) C

**Resposta:____**

**4.** *(Resposta única)* Quin és l'output d'aquest codi?

    total = 0
    for i in range(5):
        if i == 3:
            break
        total += i
    print(total)

    A) 10
    B) 6
    C) 3
    D) 7

**Resposta:____**

**5.** *(Resposta múltiple: tria'n DUES)* `def preu(base, iva=21): ...`. Quines dues crides són vàlides?

    A) preu(100)
    B) preu(iva=10)
    C) preu(100, iva=10)
    D) preu(iva=10, 100)

**Resposta:____ i ____**

**6.** *(Resposta única)* Quin és l'output d'aquest codi?

    a = [1, 2]
    b = a
    b.append(3)
    print(a, a is b)

    A) [1, 2] False
    B) [1, 2, 3] True
    C) [1, 2, 3] False
    D) [1, 2] True

**Resposta:____**

**7.** *(Completar codi)* El codi ha d'imprimir `Mitjana: 6.67`. Què ha d'anar a `(1)`?

    m = 20 / 3
    print("Mitjana: (1)".format(m))

    A) {}
    B) {:.2f}
    C) {:2}
    D) {.2f}

**Resposta:____**

**8.** *(Resposta única)* Quin és l'output d'aquest codi (`/` separa les línies)?

    try:
        print(int("5") + int("a"))
    except ValueError:
        print("V")
    except TypeError:
        print("T")
    finally:
        print("F")

    A) V / F
    B) T / F
    C) V / T / F
    D) F

**Resposta:____**

**9.** *(Resposta única)* `import math`. Quin és el valor de `math.floor(-2.5) + math.ceil(-2.5)`?

    A) -4
    B) -5
    C) -6
    D) -3

**Resposta:____**

**10.** *(Resposta única)* Quin resultat mostra `unittest` per aquesta prova?

    def test_mitjana(self):
        self.assertEqual(mitjana([4, 6]), 5)

    A) OK, perquè 5.0 == 5
    B) FAIL, perquè 5.0 no és un int
    C) ERROR, perquè assertEqual no accepta float
    D) La prova no s'executa

**Resposta:____**

## Depuració amb VSCode (15 punts)

Aquesta funció i la seva prova són en el mateix fitxer `test_paraules.py`. La prova falla amb `AssertionError: 1 != 2`:

```python
import unittest

def compta_paraula(frase, paraula):
    """Retorna quantes vegades apareix paraula a frase, sense distingir majúscules."""
    compte = 0
    for p in frase.split():
        if p == paraula:
            compte += 1
    return compte

class TestParaules(unittest.TestCase):
    def test_compta(self):
        self.assertEqual(compta_paraula("El sol i el mar", "el"), 2)

if __name__ == "__main__":
    unittest.main()
```

1. Posa un breakpoint a la línia `if p == paraula:` i executa el fitxer amb F5 (gràcies a `unittest.main()`, el depurador executa la prova).
2. Afegeix `p` i `p == paraula` al panell **Watch** i observa'ls a cada volta.
3. Mira el panell **Call Stack**: des de quina funció s'ha cridat `compta_paraula`?
4. Decideix si l'error és a la funció o a la prova (mira el docstring), corregeix-lo i explica per escrit (2-3 línies) la causa. És un error de sintaxi, d'execució o de lògica?

## Com entregar-ho (5 punts)

Els fitxers `notes.py` (corregit), `test_notes.py` (amb l'output i els comentaris), `test_paraules.py` (corregit), les respostes del simulacre en un fitxer `simulacre.md`, i una captura del depurador amb els panells Watch i Call Stack visibles.
