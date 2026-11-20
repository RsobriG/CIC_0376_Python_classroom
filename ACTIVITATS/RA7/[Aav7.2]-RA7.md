# Activitat 7.2 — Fitxers: llegir, escriure, os.path i io

## Fitxa de l'activitat

| | |
| :--- | :--- |
| **Mòdul** | 0376. Implementació d'aplicacions web |
| **Resultat d'aprenentatge** | RA7. Utilitza mòduls de la llibreria estàndard, treballa amb fitxers, gestiona errors, prova el codi i es prepara per a la certificació IT Specialist – Python de Certiport. |
| **Tipus** | Activitat d'aprenentatge  |
| **Avaluació** | Apte / No Apte |
| **Modalitat** | Individual |

## Objectiu

Crear, llegir, ampliar i esborrar fitxers de text des de Python, processar-ne el contingut i comprovar el sistema de fitxers amb `os` i `os.path`.

## Avaluació

Aquesta activitat s'avalua amb APTE / NO APTE.

## Enunciat

Crea un fitxer `activitat_7_2.py`. Fes tots els exercicis amb `with`, excepte l'1.

1. **Escriure sense `with`.** Crea el fitxer `alumnes.txt` des de Python amb `open(..., "w")`, `write()` i `close()`, amb aquest contingut (una línia per alumne):

   ```
   Marta,7.5
   Jordi,4.2
   Anna,9.1
   Pau,5.0
   ```

2. **Afegir.** Obre `alumnes.txt` en mode `"a"` i afegeix la línia `Laia,3.8`. Obre el fitxer amb VSCode i comprova que té 5 línies. En un comentari, explica què hauria passat si haguessis fet servir `"w"`.

3. **Tres maneres de llegir.** Llegeix `alumnes.txt`:
   - amb `read()`, i imprimeix el contingut i quants caràcters té (`len`);
   - amb `readlines()`, i imprimeix la llista i quantes línies té;
   - amb `readline()` dues vegades, i imprimeix les dues primeres línies **sense** el salt de línia.

4. **Processar.** Recorre `alumnes.txt` amb `for linia in f:` i escriu en un fitxer nou `aprovats.txt` el nom dels alumnes amb nota `>= 5`, un per línia. Al final, imprimeix la nota mitjana de la classe.

5. **Sistema de fitxers.** Amb `os` i `os.path`:
   - imprimeix la carpeta de treball (`os.getcwd()`) i si existeixen `alumnes.txt` i `no_existeix.txt`;
   - imprimeix la mida en bytes d'`alumnes.txt`;
   - esborra `aprovats.txt` **només si existeix**, i fes que el programa imprimeixi `"Esborrat"` o `"No existia"`. Executa el programa dues vegades seguides (comentant l'exercici 4 la segona vegada) i comprova que no dona cap error.

6. **Fitxers en memòria.** Defineix `compta_aprovats(f)`, que rebi un fitxer **ja obert**, el recorri i retorni quants alumnes tenen nota `>= 5`. Prova-la amb `alumnes.txt` i també amb `io.StringIO("Pol,8\nIu,2\n")` (ha de donar `1`). En un comentari, explica per què la mateixa funció funciona amb tots dos.

## Depuració amb VSCode

Aquest codi hauria de deixar a `registre.txt` tres línies (`inici`, `procés`, `fi`), però només en queda una:

```python
def registra(missatge):
    with open("registre.txt", "w") as f:
        f.write(missatge + "\n")

registra("inici")
registra("procés")
registra("fi")
```

1. Posa un breakpoint a la línia `registra("procés")` i executa amb F5.
2. Obre `registre.txt` a VSCode al costat del codi. Fes **step over** (F10) i, després de cada crida, mira com canvia el fitxer.
3. Corregeix el bug i explica per escrit (2-3 línies) la causa. És un error de sintaxi, d'execució o de lògica?

## Com entregar-ho

El fitxer `activitat_7_2.py` amb els comentaris, els fitxers `alumnes.txt` i `registre.txt` resultants, i una captura del depurador aturat amb el fitxer `registre.txt` obert al costat.
