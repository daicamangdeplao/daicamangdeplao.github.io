# Incident und Error

---

## 1. Motivation

Warum sollte man das kennen?

Im Betrieb und in der Fehleranalyse werden die Begriffe **Incident** und **Error** oft vermischt. Eine klare Trennung hilft bei der richtigen Priorisierung, Kommunikation und Ursachenanalyse: Reden wir über die Auswirkung auf den Service oder über die technische Ursache?

## 2. Erklärung

**Incident** (Störung/Vorfall)  
Ein Ereignis, das den normalen Betrieb eines Systems oder Services unterbricht oder dessen Qualität mindert. Es beschreibt die **Auswirkung aus Sicht des Nutzers/Betriebs** (z. B. „Checkout nicht erreichbar"). Ein Incident wird gemeldet, priorisiert (Severity), bearbeitet und hat einen Lebenszyklus (offen → behoben).

**Error** (Fehler)  
Die **technische Ursache**: ein Defekt im Code, eine falsche Konfiguration oder eine fehlgeschlagene Operation (z. B. `NullPointerException`, HTTP 500). Ein Error ist konkret und lokal messbar.

## 3. Kernunterschied

|                 | Incident                             | Error                                |
|-----------------|--------------------------------------|--------------------------------------|
| **Ebene**       | Betrieb / Service                    | Technik / Code                       |
| **Perspektive** | Nutzer / Business                    | Entwickler / System                  |
| **Beispiel**    | „Zahlung funktioniert nicht"         | `TimeoutException` beim Payment-Call |
| **Umfang**      | Kann aus **vielen** Errors entstehen | Ein einzelnes Fehlerereignis         |

## 4. Zusammenhang

Ein (oder viele) Error(s) können einen Incident **auslösen** — aber nicht jeder Error ist ein Incident. Ein abgefangener, unkritischer Error (z. B. Retry erfolgreich) bleibt oft ohne Betriebsauswirkung und ist damit kein Incident.

```
Error (technische Ursache)  ──►  ggf. Incident (Auswirkung auf Service)
```

* Error → Incident: Mehrere fehlgeschlagene Payment-Calls (Errors) führen zu „Zahlung nicht möglich" (Incident).
* Error ohne Incident: Ein Retry fängt den Fehler ab, der Nutzer merkt nichts.

> **Hinweis:** Ein Error ist **nicht automatisch die Ursache**. Er kann auch nur ein
> **Symptom** sein: Eine ausgefallene Datenbank verursacht z. B. Verbindungsfehler in
> mehreren Services.

### 4.1 Mehrere Errors zu einem Incident zusammenführen

Mehrere technische Fehler lassen sich durch **Event-Korrelation** zu einem Incident
zusammenführen. Dabei werden zusammengehörige Fehlermeldungen gruppiert und anhand ihrer
Auswirkungen bewertet — nicht einfach nur gezählt.

**Schritt 1: Fehlerereignisse erfassen**

Jedes Ereignis sollte strukturierte Informationen enthalten:

| Feld                          | Zweck                                             |
|-------------------------------|---------------------------------------------------|
| Zeitstempel                   | Fehler im gleichen Zeitraum erkennen              |
| Service und Umgebung          | Zum Beispiel `checkout`, `production`             |
| Fehlertyp / Fehlercode        | Gleichartige Fehler erkennen                      |
| `traceId` / `requestId`       | Fehler innerhalb derselben Anfrage verknüpfen     |
| Betroffene Abhängigkeit       | Zum Beispiel Payment-Provider oder Datenbank      |
| Auswirkung                    | Zum Beispiel fehlgeschlagene Bestellungen         |

Eine `traceId` verbindet Ereignisse **einer Anfrage**. Für einen Incident, der viele
Anfragen betrifft, braucht man zusätzliche Korrelationsregeln.

**Schritt 2: Zusammengehörige Ereignisse gruppieren**

* **Deduplizierung:** Wiederholungen desselben Fehlers zusammenfassen, z. B. 100 identische
  Payment-Timeouts.
* **Korrelation:** Unterschiedliche, aber zusammenhängende Fehler verbinden, z. B.
  Payment-Timeouts, Checkout-Fehler und HTTP-500-Antworten.

Eine mögliche Gruppierungsregel:

> Gleiche Produktionsumgebung + gleiche betroffene Abhängigkeit + Auftreten innerhalb von
> fünf Minuten.

**Zeitliche Nähe allein reicht nicht aus:** Zwei gleichzeitig auftretende Fehler können
unabhängig voneinander sein. Eine gemeinsame Abhängigkeit oder zusammenhängende Traces sind
stärkere Hinweise.

**Schritt 3: Auswirkungen bewerten und Incident erstellen**

Nicht jede Fehlergruppe muss einen Incident erzeugen. Beispielregel:

> Wenn mindestens zehn Zahlungsversuche innerhalb von fünf Minuten scheitern **und** die
> Fehlerquote über 5 % liegt, erstelle einen Incident „Zahlungen gestört".

Die Werte sind nur Beispiele; passende Schwellen hängen vom Service und seinen
Verfügbarkeitszielen (SLOs) ab. Ein einzelner schwerwiegender Fehler kann ebenfalls sofort
einen Incident rechtfertigen.

Existiert bereits ein passender offener Incident, werden weitere Ereignisse **diesem
zugeordnet**, statt neue Incidents anzulegen.

**Beispiel**

```text
Payment-Service: Timeout                 ┐
Checkout-Service: Zahlung fehlgeschlagen ├─ Korrelation:
Storefront: HTTP 500                     ┘  gemeinsame Payment-Abhängigkeit
                                            + gleicher Zeitraum
                                                      │
                                                      ▼
                                         Auswirkung bewerten
                                         Zahlungsquote beeinträchtigt?
                                                      │ ja
                                                      ▼
                                         Incident: „Zahlungen gestört"
                                         Zugeordnete Fehler + Zeitverlauf
```

Der Incident beschreibt zunächst die **beobachtete Störung**. Die gemeinsame technische
Ursache darf noch unbekannt sein und wird anschließend untersucht.

**Wo passiert das?** Typischerweise nicht in der Anwendung selbst, sondern im zentralen
Monitoring bzw. Incident-Management (z. B. Alerting-Regeln in Kibana/Grafana, Dynatrace,
PagerDuty, Opsgenie). Die Anwendung liefert dafür strukturierte Fehlerereignisse
(siehe *Observability – Log*).

## 5. Zusammenfassung

Ein **Error** ist die konkrete technische Ursache (Code, Konfiguration, fehlgeschlagene Operation), ein **Incident** ist die daraus resultierende Betriebs-/Service-Störung aus Nutzersicht. Errors werden im Code und in Logs gemessen, Incidents werden gemeldet, priorisiert und über ihren Lebenszyklus gesteuert. Nicht jeder Error ist ein Incident. Mehrere zusammengehörige Errors werden durch Deduplizierung und Korrelation gruppiert und erst nach Bewertung ihrer Auswirkung zu einem Incident.
