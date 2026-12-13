# Strategie für die Entwicklung eines neuen Features

## 1. Die Strategie

> Zur Entwicklung eines neuen Features müssen wir den Proof
> nachvollziehen.

Der Proof ist der Nachweis, dass ein Feature richtig funktioniert. Er
erklärt, **warum** das Feature funktioniert und **wie** es in das bestehende
System passt.

**Die Strategie lautet:** Zuerst den Proof erarbeiten und verstehen,
danach die Umsetzung delegieren.

## 2. Arbeitsteilung

KI-Agenten schreiben heute einen großen Teil des Codes. Die Umsetzung
Zeile für Zeile ist nicht mehr der Engpass. Um die detaillierte
Umsetzung kümmert sich der KI-Agent. Der Engpass liegt beim Proof.

**Der Mensch:**

-   legt die Prinzipien fest,
-   entscheidet über das Data-Design,
-   plant das Flow-Design und die Integration,
-   prüft das Ergebnis gegen den Proof.

**Der KI-Agent:**

-   schreibt den Code,
-   erstellt Konfiguration und Mapping,
-   schreibt einen Großteil der Tests.

Der Mensch muss nicht jede Zeile kennen, aber jede Entscheidung
begründen können. Fehlt der Proof, füllt der KI-Agent die Lücken selbst.
Dann weicht das Ergebnis von der Absicht ab.

## 3. Aufbau des Proofs

``` text
Proof
├── Prinzipien
└── Technische Implementierung
    ├── Data-Design: Data Model und Data Lifecycle
    └── Flow-Design: Logik-Design auf Basis der Functional Requirements
```

Die Reihenfolge ist bewusst gewählt. Ohne Prinzipien kein sinnvolles
Data-Design. Ohne Data-Design kein sauberer Flow.

## 4. Prinzipien (Nguyên lý hoạt động)

Die Prinzipien beschreiben, **warum** das Feature funktioniert. Sie sind
unabhängig von Framework, Sprache und Infrastruktur.

**Zu klären ist:**

1. Welches Problem löst das Feature, und für wen?
2. Auf welchem Mechanismus beruht die Lösung? Zum Beispiel Caching,
   Events, Idempotenz oder Optimistic Locking.
3. Welche Invarianten (điều kiện bất biến) müssen immer gelten?
4. Welche Annahmen gelten für Umgebung, Last und Nutzerverhalten?
5. Wo liegen die Grenzen des Ansatzes? Man kann auch fragen:  **Unter welchen Bedingungen löst die gewählte Idee das Problem nicht mehr zuverlässig oder nicht gut genug?**

> **Faustregel:** Wer das Prinzip nicht in zwei oder drei Sätzen
> erklären kann, hat es noch nicht verstanden. Dann ist es zu früh für
> den KI-Agenten.

## 5. Technische Implementierung (Kỹ thuật cấu hình)

Die technische Implementierung beschreibt, **wie** das Prinzip im konkreten
System umgesetzt wird. Sie besteht aus Data-Design und Flow-Design.

### 5.1 Data-Design

Daten überleben den Code. Ein falsches Datenmodell ist später teuer zu
ändern, wegen Migrationen, Abwärtskompatibilität und Bestandsdaten.
Deshalb bleibt das Data-Design in der Verantwortung des Menschen.

#### Data Model

**Zu klären ist:**

-   Welche Entitäten und Attribute sind neu, welche werden erweitert?
-   Welche Beziehungen und Kardinalitäten gibt es?
-   Was muss eindeutig sein?
-   Welche Felder sind Pflicht, welche optional? Welche Default-Werte
    sind sinnvoll?
-   Bleibt das Modell abwärtskompatibel zu Daten und Schnittstellen?

#### Data Lifecycle

**Zu klären ist:**

-   **Erzeugung:** Wer oder was legt die Daten an, und wann?
-   **Änderung:** Welche Zustände gibt es, und welche Übergänge sind
    erlaubt?
-   **Lesen:** Wer liest die Daten? Werden sie gecacht oder indiziert?
    Wie oft werden sie invalidiert?
-   **Aufbewahrung:** Wann wird archiviert oder gelöscht? Welche
    rechtlichen Vorgaben gelten?
-   **Migration:** Was passiert beim Deployment mit den Bestandsdaten?

**Beispiel für einen Lebenszyklus:**

``` text
angelegt --> aktiv --> archiviert --> gelöscht
                |
                └--> storniert
```

### 5.2 Flow-Design (Logik-Design)

Das Flow-Design beschreibt, **wie** die Logik abläuft. Es hängt direkt von
den Functional Requirements ab.

**Vorgehen:**

-   Jede Functional Requirement in einen Ablauf übersetzen: Auslöser,
    Schritte, Ergebnis.
-   Für jeden Ablauf Normalfall und wichtigste Fehlerfälle beschreiben.
-   Jeden Schritt einer Komponente zuordnen, etwa Controller, Service,
    Job oder Event-Listener.

> **Zentrale Frage:** Wie wird die Logik in das bestehende System
> integriert?

**Zu klären ist:**

-   An welchen Erweiterungspunkten docken wir an? Zum Beispiel Hooks,
    Interceptors, Events oder Strategien.
-   Welche bestehenden Komponenten werden wiederverwendet, welche
    verändert?
-   Läuft der Eingriff synchron oder asynchron? Was passiert bei
    Timeouts oder Teilerfolgen?
-   Wo liegen die Transaktionsgrenzen? Muss die Operation idempotent
    sein?
-   Welche Seiteneffekte entstehen auf Caches, Suchindizes, externe
    Systeme und Benachrichtigungen?
-   Wie wird das Feature beobachtbar, über Logging, Metriken und
    Tracing?
-   Lässt sich das Feature per Feature Toggle ein- und ausschalten?

## 6. Vorgehen in der Praxis

1.  **Prinzip klären:** in wenigen Sätzen aufschreiben.
2.  **Data-Design entwerfen:** Datenmodell und Lebenszyklus festlegen.
3.  **Flow-Design entwerfen:** Abläufe ableiten, Integrationspunkte
    festlegen.
4.  **Gate:** den Proof prüfen, allein, im Team oder im Review.
5.  **Delegieren:** den Proof als Kontext an den KI-Agenten geben. Der
    Auftrag nennt Ort, Ziel, Inhalt, Gate und Beweis.
6.  **Verifizieren:** das Ergebnis gegen den Proof prüfen, nicht gegen
    das Bauchgefühl.
7.  **Iterieren:** bei Abweichungen zuerst den Proof anpassen, dann den
    Code neu erzeugen.

**Beim Verifizieren fragen wir:**

-   Gelten die Invarianten aus den Prinzipien?
-   Entspricht das umgesetzte Modell dem Data-Design?
-   Folgt der Code den geplanten Abläufen und Integrationspunkten?

## 7. Fazit

Der KI-Agent übernimmt die detaillierte Umsetzung. Die Verantwortung des
Entwicklers verschiebt sich vom Schreiben des Codes zum Nachvollziehen
des Proofs.

-   Die **Prinzipien** erklären, warum das Feature funktioniert.
-   Das **Data-Design** legt fest, welche Daten es gibt und wie sie
    leben.
-   Das **Flow-Design** beschreibt, wie die Logik abläuft und sich in
    das System einfügt.

Wer den Proof versteht, kann die Arbeit des KI-Agenten steuern und
prüfen. Wer ihn nicht versteht, kann nur hoffen, dass der generierte
Code stimmt.
