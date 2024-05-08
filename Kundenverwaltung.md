# Mini-Pflichtenheft: [Miniprojekt/Kundenverwaltung]

## 1. Problemstellung und Anforderungen
### Problemstellung:
Das Fitnessstudio „Kraftklub“, welches Deutschland weit in 4 verschiedenen Standorten vertreten ist, benötigt eine Verwaltungssoftware zur generellen Verwaltung ihrer verschiedenen Prozessabläufe. Die Entwicklung diese Software wird vom Auftragnehmer „FS223 GmbH & Co“ übernommen.
Zum derzeitigen Zeitpunkt verwalten die verschiedenen Standorte dezentralisiert die Verwaltung der benannten Prozessabläufe selbstständig.
Das Ziel des Projektes ist es eine effiziente Verwaltungssoftware zu erstellen, aufgrund von welcher betrieblichen Abläufen langfristig optimiert und Ressourcen effektiver verwaltet werden können.
Die Teilanwendung, welche von unserer Untergruppe entwickelt wird behandelt den Themenbereich der Kundenverwaltung.
Dieser Themenbereich beinhaltet die Erfassung der Stammdaten von Kunden und die Verwaltung von Stammdaten aus Sicht des Users, sowie der Admins.
Nicht unter diesen Themenbereich fallend ist die Erstellung einer Login-/Registrierungs-Maske, sowie die ursprüngliche Aufnahme von Login-Daten.

## 2. Anforderungen:
Das Fitnessstudio benötigt eine effiziente Verwaltungssoftware, um seine betrieblichen Abläufe zu optimieren und Ressourcen effektiver zu verwalten.
### 2.1 Muss Ziele:
- Festlegen von Stammdaten
- Bearbeitung von Stammdaten via User-Ansicht
- Bearbeitung von Stammdaten via Admin-Ansicht
### 2.2 Soll Ziele:
- Erstellen von User-Dashboard
- Erstellen von graphischer Oberfläche

### 2.3 Kann Ziele:
- Auswählen von Kursen
- Guthaben einsehen/verwalten
- Mitgliedschaftsverwaltung

### 2.4 Abgrenzungskriterien:
- Login-/ Registrierungs-Maske für den User erstellen
- Erstellen von Kursen


## 3. Anwendungsfalldiagramm
### 3.1 Anwendungsfalldiagramm - User-Sicht
![Kundenverwaltung_1](https://github.com/FS223/miniprojekt/assets/147699780/c5385683-8dae-4f11-a7ae-f7e648e2c2d1)

### 3.2 Anwendungsfalldiagramm - Admin-Sicht
![Kundenverwaltung_2](https://github.com/FS223/miniprojekt/assets/147699780/aed1707e-59b2-4431-a568-c7f3532e9b5d)


## 4. Skizze der Benutzerführung
[Hier zeichnest du eine einfache Skizze der Benutzeroberfläche und erklärst kurz die Navigation und die Interaktionsmöglichkeiten für den Benutzer.]

## 5. Testplan
Aufgrund der Wichtigkeit der erhöhten Sicherheit unserer Teilanwendung, testen wir diese anhand von verschiedensten Testverfahren.
Zu diesen Testverfahren zählen:
- GUI-Tests
  - Anforderung: Sicherstellung der Funktionalität der GUI-Elemente unter verschiedensten Bedingungen
  - Umsetzung: Manuelle Test, durchgeführt von ausgewählten Testpersonen.
               Datenbank auf Funktion testen und bei gegebenen Fehlern eine passende Fehlermeldung via MessageBox ausgeben.
  - Hilfsmittel: Postman um Datenbankabfragen zu simulieren

- Unit-Tests
  - Anforderung: Sicherstellung der Übersetzung der Daten der Datenbank in den jeweiligen C# Klassen
  - Umsetzung: Definierung der Datenbanktabellen in C# Klassen
               Übersetzer der Datenbank-Outputs implementieren
               Unit-Tests für definierte Testfälle festlegen
  - Hilfsmittel: Visual Studio 2022, MSTest

## 6. Darstellung des geplanten Systems
### Klassendiagramm/ERM:
[Hier fügst du das Klassendiagramm oder das Entity-Relationship-Modell ein, das die Struktur und Beziehungen der Systemkomponenten zeigt.]
![minip drawio](https://github.com/FS223/miniprojekt/assets/108408420/c09af419-3f74-4659-bf72-8b2ddcd25d8f)

### Schnittstellenbeschreibung:
[Hier beschreibst du die geplanten Schnittstellen und Methoden des Systems, die verwendet werden sollen, um auf die Funktionalitäten zuzugreifen.]

### Grobalgorithmus:
[Wenn nötig, füge hier den Grobalgorithmus der Kernalgorithmen als Pseudo-Code, PAP, Struktogramm oder Aktivitätsdiagramm ein.]
