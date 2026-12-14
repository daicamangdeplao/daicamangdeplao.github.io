# Notification Feature in E-Commerce System

Ein sinvoller Ansatz ist, Notification Feature als Subsystem zu implementieren. Dies ermöglicht eine Wiederverwendung des Features in anderen Teilen des Ssytem.

## Welches Problem löst das Notification-Feature?

Notification-Feature ermöglicht es, Benachrichtigungen an Benutzer zu senden, wenn bestimmte Ereignisse eintreten.

## Auf welchem Mechanimus beruht die Lösung?

Notification-Feature **bassiert auf** einem Event-Driven-Architecture (EDA), bei dem Erreignisse ausgelöst werden, wenn bestimmte Bedingungen erfüllt sind.

Ein Message Broker übernimmt die asynchrone Übertragung und Verteilung dieser Events zwischen den verschiedenen Systemkomponenten. Die Notification-Komponente konsumiert die relevanten Events und löst daraufhin entsprechende Benachrichtigungen aus.

## Welche Invarianten müssen für das Notification-Feature gelten?

Allgemein definieren die wichtigsten Invarianten die grundlegenden Anforderungen an die Korrektheit (Correctness) und Sicherheit (Safety) des Features.

Für das Notification-Feature gelten folgende Invarianten:

Das Notification-Feature ist korrekt, wenn:
* Die Verarbeitung desselben Events deterministisch und idempotent erfolgt, sodass keine doppelten Notifications entstehen.
* Fehlgeschlagene Zustellversuche nicht zum Verlust einer Notification führen. Die Zustellung muss nachvollziehbar sein und bei Bedarf erneut versucht werden können.

Das Notification-Feature ist sicher, wenn:
* Notifications ausschließlich den jeweils berechtigten Benutzern zugänglich sind.
* Benutzer weder Notifications anderer Benutzer einsehen noch diese verändern können.

## Welche Annahmen gelten für Umgebung, Last und Nutzerverhalten?

Für den Architekturentwurf des Notification-Features werden folgende Annahmen getroffen:

Umgebung (Environment):
* Das Feature ist Bestandteil einer bestehenden Webanwendung mit Backend und relationaler Datenbank.
* Für die asynchrone Kommunikation steht ein Message Broker zur Verfügung.
* Externe Dienste, beispielsweise ein E-Mail-Provider, können zur Zustellung von Notifications verwendet werden.

Last (Load):
* Das System muss mehrere Notifications parallel verarbeiten können.
* Das Notification-Aufkommen kann abhängig von Geschäftsereignissen zeitweise schwanken.
* Die asynchrone Verarbeitung ermöglicht eine Entkopplung von der Ausführung der Business-Prozesse.

Nutzerverhalten (User Behavior):
* Benutzer können mehrere Notifications erhalten.
* Notifications werden nicht zwangsläufig unmittelbar nach ihrer Erstellung abgerufen oder gelesen.
* Benutzer können Notifications als gelesen markieren.
* Benutzer können gleichzeitig über mehrere Geräte oder Browser auf die Anwendung zugreifen.

## Wo liegen die Grenzen des Ansatzes?

Der gewählte Ansatz auf Basis einer Event-Driven Architecture und asynchroner Verarbeitung bietet einige Vorteile, bringt jedoch auch technische und fachliche Einschränkungen mit sich.

Technische Grenzen:
* Eine sofortige Zustellung von Notifications kann nicht garantiert werden, da die Verarbeitung asynchron erfolgt.
* Die Verarbeitung hängt von der Verfügbarkeit des Message Brokers ab.
* Eine Exactly-once-Verarbeitung kann nicht ohne Weiteres garantiert werden. Daher muss die Anwendung eine idempotente Verarbeitung sicherstellen.
* Die Zustellung über externe Dienste, beispielsweise E-Mail-Provider, liegt teilweise außerhalb der Kontrolle des Systems.

Fachliche Grenzen:
* Eine erfolgreiche Zustellung bedeutet nicht zwangsläufig, dass der Benutzer die Notification tatsächlich gelesen oder wahrgenommen hat.
* Die Zustellung über bestimmte Kanäle kann durch Benutzereinstellungen oder externe Einschränkungen verhindert werden.

Betriebliche Grenzen:
* Der Betrieb eines Message Brokers sowie die Überwachung der asynchronen Verarbeitung erhöhen die Komplexität der Infrastruktur.
* Retry-Mechanismen, Dead Letter Queues und Monitoring müssen zusätzlich implementiert und betrieben werden.
