Hier ist eine **umfangreiche Zusammenfassung** beider Vorlesungsreihen (Operations Research & Statistik), strukturiert als Lernskript zur Klausurvorbereitung. Sie bündelt die Inhalte aus den bereitgestellten Folien auf den Punkt.

---

# TEIL A: OPERATIONS RESEARCH (OR)
*Optimierung von Entscheidungsprozessen mittels mathematischer Modelle.*

## I. Lineare Optimierung (Linear Programming - LP)
Das Herzstück des OR. Es geht darum, eine Zielfunktion (Gewinn max. oder Kosten min.) unter Einhaltung von Restriktionen (Nebenbedingungen) zu optimieren.

### 1. Modellierung & Darstellungsformen
* **Grundmodell:**
    * Zielfunktion: $Z = c_1x_1 + \dots + c_nx_n \to \text{max/min}$
    * Nebenbedingungen (NB): $a_{i1}x_1 + \dots \le b_i$
    * Nichtnegativitätsbedingung (NNB): $x_j \ge 0$
* **Normalform:** Umwandlung von Ungleichungen ($\le$) in Gleichungen ($=$) durch Einführung von **Schlupfvariablen** ($x_{n+1}$).
    * *Bedeutung:* Schlupfvariablen repräsentieren ungenutzte Kapazität.
* **Kanonische Form & Matrixschreibweise:** Vorstufe für das Simplex-Verfahren, oft als $Ax=b$ dargestellt.

### 2. Simplex-Algorithmus (Lösungsverfahren)
Ein iteratives Verfahren, das von "Ecke zu Ecke" des zulässigen Lösungsraums springt.
* **Ablauf (Primaler Simplex):**
    1.  **Pivotspalte wählen:** Variable mit dem negativsten Wert in der Zielfunktionszeile (bei Maximierung). Sie kommt *in* die Basis (Basiswechsel).
    2.  **Pivotzeile wählen:** Engpass-Regel (Quotientenkriterium $b_i / a_{is}$). Kleinster positiver Quotient gewinnt. Variable fliegt *aus* der Basis.
    3.  **Umrechnung:** Gauß-Jordan-Algorithmus, um Einheitsvektor zu erzeugen.
* **Dualer Simplex:** Startet mit einer unzulässigen Lösung (rechte Seite $b_i$ negativ), aber optimaler Zielfunktion. Wird genutzt, um Zulässigkeit herzustellen (z.B. wenn nachträglich eine NB eingefügt wird).
* **Sonderfälle:**
    * *Degeneration:* Basisvariable wird 0 (Kreisen des Algorithmus möglich).
    * *Unbeschränktheit:* Zielfunktion wächst ins Unendliche.
    * *Keine zulässige Lösung:* Widersprüchliche Nebenbedingungen.

### 3. Dualität
Jedes LP (Primal) hat ein Spiegelbild (Dual).
* **Ökonomische Interpretation:**
    * Primal: "Was und wie viel produziere ich?" (Mengenplanung).
    * Dual: "Was ist eine Ressourceneinheit wert?" (Ressourcenbewertung).
* **Schattenpreise ($w_i$):** Der Wert der dualen Variablen gibt an, um wie viel sich der Zielfunktionswert verbessert, wenn eine Einheit mehr der Ressource verfügbar wäre (Opportunitätskosten).

---

## II. Transportproblem
Ein spezielles LP zur Minimierung von Transportkosten zwischen Anbietern ($a_i$) und Nachfragern ($b_j$).

### 1. Eröffnungsverfahren (Startlösung finden)
* **Nordwesteckenregel:** Simpel, füllt Matrix von oben links nach unten rechts. Ignoriert Kosten (oft schlechte Lösung).
* **Spaltenminimum-Methode:** Sucht in jeder Spalte den günstigsten Anbieter. Besser als Nordwestecke.

### 2. Optimierungsverfahren
* **Stepping-Stone-Methode:**
    * Sucht "Zyklen" im Tableau.
    * Berechnet Opportunitätskosten für Nicht-Basis-Felder.
    * Wenn eine Verbesserung möglich ist (negativer Zykluswert), wird Menge entlang des Zyklus verschoben ($\pm \theta$).

---

## III. Graphentheorie & Netzplantechnik

### 1. Graphentheorie (Wege & Bäume)
Grundlage: Knoten ($V$) und Kanten/Pfeile ($E$).
* **Dijkstra (Greedy):** Findet kürzesten Weg von Startknoten zu allen anderen. Nutzt Menge markierter Knoten ($MK$). *Voraussetzung:* Keine negativen Kantenbewertungen.
* **FIFO (Queue-basiert):** Findet kürzeste Wege, erlaubt Rückkehr von Knoten in die Warteschlange. Funktioniert auch bei negativen Kanten (sofern keine negativen Zyklen).
* **Triple (Floyd-Warshall):** Berechnet kürzeste Wege zwischen *allen* Knotenpaaren durch Iteration über alle möglichen Zwischenknoten ($c_{ik} + c_{kj} < c_{ij}$).
* **Kruskal (Minimal spannender Baum):** Verbindet alle Knoten mit minimalen Gesamtkosten. Sortiert Kanten aufsteigend und fügt hinzu, solange kein Kreis entsteht.

### 2. Netzplantechnik (Projektmanagement)
Modellierung von Vorgängen und Abhängigkeiten.
* **Struktur:** Vorgangsknotennetzplan. Pfeile zeigen Abhängigkeiten (Normalfolge, Sprungfolge etc.).
* **Zeitplanung:**
    * **Vorwärtsrechnung:** Ermittlung von **FAZ** (Frühester Anfang) und **FEZ** (Frühester Ende). Man nimmt das *Maximum* der Vorgängerpfade.
    * **Rückwärtsrechnung:** Ermittlung von **SAZ** (Spätester Anfang) und **SEZ**. Man nimmt das *Minimum* der Nachfolgerpfade.
* **Pufferzeiten:**
    * **GP (Gesamtpuffer):** $SAZ - FAZ$. Puffer ohne Projektverzug.
    * **FP (Freier Puffer):** Puffer, ohne den *frühesten* Start des Nachfolgers zu gefährden.

---
---

# TEIL B: STATISTIK
*Umgang mit Daten und Unsicherheit.*

## I. Deskriptive Statistik (Daten beschreiben)

### 1. Eindimensionale Merkmale
* **Lageparameter:**
    * *Arithmetisches Mittel ($\bar{x}$):* Durchschnitt (anfällig für Ausreißer).
    * *Median ($x_{med}$):* Der Wert genau in der Mitte einer sortierten Reihe (robust).
    * *Modus:* Häufigster Wert.
* **Streuungsparameter:**
    * *Varianz ($s^2$):* Mittlere quadratische Abweichung. **Wichtig:** Verschiebungssatz nutzen ($s^2 = \overline{x^2} - \bar{x}^2$).
    * *Standardabweichung ($s$):* Wurzel der Varianz (gleiche Einheit wie Daten).
    * *Quantile:* Teilen Daten in Abschnitte (z.B. 25%-Quartil).

### 2. Zweidimensionale Analyse (Zusammenhänge)
* **Kontingenzanalyse (Diskret):** Kreuztabellen für nominale/ordinale Daten. Bedingte Häufigkeiten ($h(a_i | b_j)$).
* **Korrelation (Stetig):**
    * *Kovarianz ($s_{xy}$):* Maß für gemeinsamen Trend.
    * *Bravais-Pearson-Koeffizient ($r$):* Normiertes Maß zwischen -1 und +1. $r=1$ (perfekt linear positiv), $r=0$ (kein linearer Zshg.).
* **Lineare Regression:**
    * Modell: $y = a + b \cdot x$.
    * Methode der kleinsten Quadrate (OLS): Minimierung der quadratischen Abstände der Punkte zur Geraden.
    * *Bestimmtheitsmaß ($R^2$):* Wie viel Prozent der Streuung erklärt mein Modell? (Verhältnis erklärte vs. totale Varianz).

---

## II. Wahrscheinlichkeitsrechnung (Theorie)

### 1. Grundlagen & Regeln
* **Axiome (Kolmogorov):** Wahrscheinlichkeit $P(A) \ge 0$; $P(\Omega)=1$; Additivität bei disjunkten Ereignissen.
* **Bedingte Wahrscheinlichkeit:** $P(A|B) = \frac{P(A \cap B)}{P(B)}$. "Wahrscheinlichkeit von A, wenn B schon passiert ist."
* **Satz von Bayes:** Dreht die Bedingung um. Von $P(B|A)$ auf $P(A|B)$ schließen.
    * Formel: $P(A|B) = \frac{P(B|A) \cdot P(A)}{P(B)}$.
    * Anwendung: Falsch-Positiv-Raten bei Tests, Monty-Hall-Problem.
* **Unabhängigkeit:** $P(A \cap B) = P(A) \cdot P(B)$.

### 2. Zufallsvariablen (ZV)
* **Diskret:** Zählbare Werte (z.B. Würfel). Beschrieben durch Wahrscheinlichkeitsfunktion $f(x) = P(X=x)$.
* **Stetig:** Messbare Werte (z.B. Zeit, Gewicht). Beschrieben durch **Dichtefunktion** $f(x)$. Wahrscheinlichkeit für exakten Wert ist 0. Wahrscheinlichkeit ist Fläche unter der Kurve (Integral).
* **Verteilungsfunktion ($F(x)$):** Kumuliert Wahrscheinlichkeiten ($P(X \le x)$).

### 3. Theoretische Verteilungen
* **Binomial ($n, p$):** Ziehen *mit* Zurücklegen. Zählt Anzahl Erfolge $k$ bei $n$ Versuchen.
* **Normalverteilung ($\mu, \sigma$):** Die Glockenkurve. Symmetrisch.
    * *Zentraler Grenzwertsatz:* Summen von unabhängigen ZV streben gegen die Normalverteilung (egal wie die ZV einzeln verteilt sind).
    * *Standardisierung:* Jede Normalverteilung kann in die Standardnormalverteilung $N(0,1)$ transformiert werden: $z = \frac{x - \mu}{\sigma}$.

---

## III. Induktive Statistik (Schätzen)

### Parameterschätzung
Wie komme ich von Daten auf die Parameter ($\mu, \sigma, p$) meiner Verteilung?
* **Maximum Likelihood Estimation (MLE):**
    * *Idee:* Welche Parameter machen meine beobachteten Daten *am wahrscheinlichsten*?
    * *Vorgehen:* Likelihood-Funktion aufstellen (Produkt der Wahrscheinlichkeiten) -> Logarithmieren (Log-Likelihood, macht aus Produkt Summe) -> Ableiten und gleich 0 setzen.
* **Momentenmethode:** Gleichsetzen von theoretischen Momenten ($E(X)$) mit empirischen Momenten ($\bar{x}$).

---

### Verknüpfung der Fächer (Der "Aha"-Effekt für die 1,0)
1.  **Netzplan als LP:** Man kann die Berechnung der Frühesten Anfangszeiten eines Netzplans auch als Lineares Optimierungsproblem formulieren (Minimiere Summe der Startzeiten unter Nebenbedingungen der Vorgängerdauern).
2.  **Wahrscheinlichkeit im OR:** In der Realität sind Dauern im Netzplan oder Nachfragen im Transportproblem oft nicht fix, sondern Zufallsvariablen (führt zu *Stochastischem OR*).
3.  **Transport & Graphen:** Das Transportproblem ist ein Spezialfall eines Graphenproblems (Min Cost Flow).
