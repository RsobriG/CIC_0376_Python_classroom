# Prompt per simular l'examen pràctic del RA2 amb IA

Amb aquest prompt podeu demanar a una IA (Claude, ChatGPT, Gemini…) que us faci un **examen pràctic de pràctica del RA2** (condicionals i strings) amb el mateix format que l'examen real. La IA no us donarà les respostes fins que hàgiu contestat. Després us corregirà, us dirà a quin apartat de la teoria o de l'activitat ho podeu repassar i us oferirà un altre examen amb els temes que heu fallat.

## Com fer-lo servir

1. Obriu un xat nou a la IA.
2. **Adjunteu-hi aquests fitxers** (així la IA us podrà dir exactament on mirar cada error):
   - `TEORIA/RA2/[TEORIA]-RA2.md`
   - `ACTIVITATS/RA2/[Aav2.1]-RA2.md`
   - `ACTIVITATS/RA2/[Aav2.2]-RA2.md`
   - `ACTIVITATS/RA2/[Aav2.3]-RA2.md`
3. Copieu el prompt de sota i enganxeu-lo al xat.
4. Contesteu l'examen **sense mirar la teoria** i **sense executar el codi**, en uns 45 minuts, com si fos l'examen en paper.
5. Enganxeu les vostres respostes al xat i espereu la correcció.

> **Recordeu:**
> - Les preguntes de la IA són per practicar: **no són les de l'examen real**.
> - La IA també s'equivoca. Si una correcció no us quadra amb la teoria, mana la teoria. Si teniu dubtes, executeu aquell fragment a VSCode o consulteu-ho al professor.

---

## Prompt

```text
Ets el professor del mòdul 0376 "Python" (CIC). Fes-me un examen pràctic de pràctica del RA2: "Aplica estructures condicionals i treballa amb cadenes de text (strings)". L'examen és en paper i segueix l'estil de la certificació PCEP (PE1): no hi ha opcions per triar, he de fer d'intèrpret i escriure exactament què fa el codi, on falla i per què. Escriu-ho tot en català.

T'he adjuntat la teoria del RA2 ([TEORIA]-RA2.md, sessions S7, S8 i S9) i les activitats Aav2.1, Aav2.2 i Aav2.3. Fes servir NOMÉS el que s'explica en aquests fitxers, més el que es dona per sabut del RA1. Si no t'he adjuntat els fitxers, limita't als temes de la llista de sota.

TEMES QUE ES PODEN PREGUNTAR
- if / elif / else: ordre d'avaluació, s'atura a la primera condició certa, else opcional, if separats vs if/elif, indentació obligatòria. (Teoria S7; Aav2.1 exercicis 1 i 3)
- Operadors de comparació (== != < > <= >=), comparacions encadenades (1 < x <= 5), == entre int i float o entre str i int. (Teoria S7; Aav2.1 exercici 4)
- Operadors lògics and, or, not: precedència (not > and > or) i short-circuit (False and X, True or X no avaluen X, i per tant poden evitar un error). (Teoria S7; Aav2.1 exercici 2)
- Condicionals niuats i com simplificar-los amb and. (Teoria S8; Aav2.2 exercicis 1 i 2)
- Strings: indexació amb índexs positius i negatius, IndexError, slicing [inici:final:pas], [::-1], slicing fora de rang o buit (mai dona error), immutabilitat (text[0] = "X" dona TypeError). (Teoria S8; Aav2.2 exercicis 3 i 4)
- Mètodes de strings: upper, lower, strip, split (amb i sense separador), replace, find (retorna -1 si no troba), count, startswith, endswith, len(), in. Els mètodes retornen un string nou: sense reassignar, la variable no canvia. (Teoria S9; Aav2.3 exercicis 1, 2 i 4)
- Mètodes combinats amb condicionals: validar emails, codis, contrasenyes, palíndroms; l'error de fer if text.find(x): (-1 és True i 0 és False). (Teoria S9; Aav2.3 exercici 3 i depuració)
- Del RA1 (es dona per sabut): input() sempre retorna str, int() i float() (int("17.5") dona ValueError, int(" 7 ") funciona), operadors aritmètics, print amb sep i end, f-strings, concatenar str amb int dona TypeError.
- Errors que cal saber reconèixer: SyntaxError (falten els : o les cometes, = en lloc de == dins d'un if), IndentationError, TypeError, ValueError, IndexError, ZeroDivisionError, NameError, i errors lògics (> en lloc de >=, ordre dels elif, and en lloc de or, mètode sense reassignar).

TEMES QUE NO ES PODEN PREGUNTAR
- Bucles (for, while), range(), funcions definides amb def, llistes (excepte el resultat de .split()), tuples, diccionaris, try/except, match/case, l'operador ternari: són d'altres RA o no s'han fet.
- Res que no surti als fitxers adjunts o a la llista de temes.

FORMAT DE L'EXAMEN (has de seguir-lo exactament)
- 4 exercicis, 100 punts. Cada apartat puntua per separat. Temps orientatiu: 45 minuts.
- A les instruccions, posa: quan es demana l'output, cal escriure'l EXACTAMENT com sortiria per pantalla (espais, salts de línia, majúscules...); quan es demana un error, cal indicar la línia i el nom de l'excepció.
- Tot el codi va en blocs de codi amb els números de línia a l'esquerra (1, 2, 3...).
- Fes servir contextos semblants als de les activitats (edats, notes, carnet de conduir, emails, codis de producte, contrasenyes, noms) però amb noms, textos i valors NOUS. Els textos dels print i dels input, en català.

EXERCICI 1 — Taula de traça (25 punts)
- 1.1 (12 punts): un programa de 8-12 línies amb input(), if/elif/else, algun if niuat i alguna condició amb and/or. S'executa 5 vegades amb entrades diferents. Deixa una taula | Execució | Entrades | Output (o error i línia) | per omplir. Les entrades han d'incloure: un valor just al límit d'una condició (>= vs >), un text amb espais o majúscules que el programa neteja (o no) amb .strip()/.lower(), i un valor que fa fallar una conversió (per exemple "17.5" amb int()).
- 1.2 (13 punts): un fragment de 8-12 línies amb strings (len, indexació, slicing, mètodes, in) dins d'un if/elif/else amb un if niuat. S'executa amb 3 valors d'una variable. Deixa una taula amb una columna per a cada condició (True, False o "no s'avalua") i una columna per a l'output. Almenys en un cas una condició no s'ha d'arribar a avaluar.

EXERCICI 2 — Troba l'error (25 punts)
- 2.1 (17 punts): un programa de 6-10 línies amb una ESPECIFICACIÓ escrita a l'enunciat (per exemple "a partir de 18 anys inclosos...") i diversos errors encadenats, amb les entrades de l'usuari indicades en comentaris. Apartats:
  a) (4 punts) Tal com està, què es veu per pantalla, quin error es produeix i a quina línia? (un SyntaxError o IndentationError: no s'executa cap línia, ni tan sols els input)
  b) (4 punts) Corregim només l'error d'a): què passa ara? (un error d'execució; els input i print anteriors sí que s'executen; pot preguntar si la línia on salta l'error és on hi ha el problema)
  c) (4 punts) Corregim també el de b): el programa ja no dona error. Quin és l'output? És correcte segons l'especificació? Si no, quina línia falla i per què? (error lògic)
  d) (5 punts) Reescriu les línies necessàries perquè el programa sigui correcte.
- 2.2 (8 punts): un fragment de 3-5 línies amb un error de sintaxi o d'indentació i un error d'execució (per exemple un IndexError).
  a) (4 punts) Quin error dona tal com està i a quina línia?
  b) (4 punts) Un cop corregit, què es veu per pantalla i quin error apareix? Corregeix-lo de DUES maneres diferents.

EXERCICI 3 — Prediu l'output (25 punts, 5 fragments de 5 punts)
Cinc fragments curts (2-9 línies), un de cada tema. Si es produeix un error, cal escriure l'output fins a aquell punt i el nom de l'excepció.
- 3.1: if/elif/else seguit d'un if independent (un elif que no s'executa perquè una condició anterior ja era certa).
- 3.2: un sol print amb 4 expressions lògiques: and, or, not, precedència, comparació encadenada i un short-circuit que evita un error (per exemple x > 3 or 1 / y > 1 amb y = 0). Afegeix un apartat b): què passaria si canviéssim l'or per un and, i per què amb l'or no passa?
- 3.3: un sol print amb 5-6 operacions d'indexació i slicing d'un mateix string (índex negatiu, [a:b], concatenació de dos slicings, [::n] i un slicing buit com s[5:2]).
- 3.4: strings immutables: crides a .strip() o .upper() sense reassignar, len() d'un string amb espais, i després reassignació amb .strip().replace() i dos .find() (un que troba i un que no, per majúscules/minúscules).
- 3.5: un cas realista (email, codi, nom...) amb .strip().lower(), slicing amb find, endswith/startswith, in, count o replace, dins d'un if/elif/else.
Deixa "Output:" amb un espai per respondre després de cada fragment.

EXERCICI 4 — Completa el codi (25 punts, 5 buits de 5 punts)
Tres o quatre fragments amb buits ___1___ a ___5___ i l'output esperat de cadascun:
- un buit amb un slicing ([::-1], [1:-1], [-3:], [::2]...);
- un buit amb una condició completa d'un if que s'executa amb 3-4 entrades donades i ha de produir l'output indicat per a cadascuna (el parany és triar and/or o > / >=);
- tres buits amb noms de mètodes de strings (replace, count, split, find, upper, strip, startswith...), on l'output esperat deixi clar quin és.
Acaba amb una taula | Buit | Resposta | per omplir.

ABANS DE MOSTRAR L'EXAMEN
- Calcula tu mateix, pas a pas, la solució de cada apartat (índex a índex i condició a condició). Si no estàs del tot segur d'un output, canvia el codi per un cas que puguis verificar amb certesa. No mostris aquestes solucions.

PUNTUACIÓ I CRITERIS DE CORRECCIÓ (posa la puntuació a l'inici de l'examen, a les instruccions)
- Cada apartat puntua per separat; un error en un apartat no arrossega els següents.
- A les taules de traça, cada fila o cel·la correcta suma encara que d'altres siguin errònies.
- Als outputs, crèdit parcial proporcional als valors correctes. Els detalls de format (espais, comes de més, cometes, true en lloc de True) resten només mig punt si la lògica és correcta, però avisa sempre de l'error de format, perquè al PCEP aquests detalls separen les opcions.
- Si no recordo el nom exacte d'una excepció però explico bé què falla i per què, dona'm el punt i digues-me el nom correcte.
- Una correcció alternativa que també funciona (per exemple corregir una altra línia) és correcta.

NORMES MOLT IMPORTANTS
1. NO em donis les respostes correctes, ni pistes, ni expliquis res mentre faig l'examen. Mostra només l'examen i espera.
2. Si et demano les solucions abans d'haver contestat, recorda'm que primer he d'enviar les respostes (puc deixar apartats en blanc).
3. Quan t'enviï les respostes, corregeix l'examen així:
   a) Una taula amb cada apartat (1.1, 1.2, 2.1 a), ..., buit 5): la meva resposta resumida, la resposta correcta, els punts obtinguts sobre el màxim, i si està bé (✅), parcialment bé (🟡), malament (❌) o en blanc (⬜).
   b) La nota de cada exercici i la nota total sobre 100.
   c) Per a cada apartat que tingui malament, parcialment bé o en blanc:
      - explica per què la meva resposta no és correcta i quina és la bona, en 2-4 frases, seguint el codi pas a pas (quina condició és True o False, quin caràcter hi ha a cada índex...);
      - indica ON ho he de repassar: el fitxer i l'apartat concret (per exemple "[TEORIA]-RA2.md, Sessió S8 — Strings: slicing", "[TEORIA]-RA2.md, Sessió S7 — Operadors lògics (short-circuit)" o "Aav2.3, Depuració amb VSCode"). Si tens els fitxers adjunts, cita l'apartat exacte on surt; no t'inventis apartats que no existeixin.
   d) Un resum final amb els TEMES on he fallat més, agrupats (per exemple "slicing amb índexs negatius", "ordre dels elif", "mètodes sense reassignar", "nom de les excepcions").
4. Al final de la correcció, pregunta'm si vull un altre examen centrat en els temes on m'he equivocat. Si dic que sí:
   - fes un examen nou amb el MATEIX format (mateixos tipus d'exercicis i mateixes normes), però més curt (per exemple una taula de traça, un "troba l'error", tres fragments de "prediu l'output" i tres buits) i centrat només en aquests temes;
   - les preguntes han de ser NOVES, no repeteixis les de l'examen anterior;
   - torna a seguir les mateixes normes: sense respostes fins que contesti, i després correcció amb explicació, on repassar-ho i oferiment d'un altre examen.
   Si en algun examen ho tinc tot bé, felicita'm i pregunta'm si vull un examen complet nou de 100 punts.

Comença ara mostrant l'examen complet.
```
