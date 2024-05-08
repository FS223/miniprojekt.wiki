# Mini-Pflichtenheft: [Miniprojekt/Kundenverwaltung]

## 1. Problemstellung und Anforderungen
### Problemstellung:
Das Fitnessstudio benötigt eine effiziente Verwaltungssoftware, um seine betrieblichen Abläufe zu optimieren und Ressourcen effektiver zu verwalten.

### Anforderungen:
## Muss Ziele:
- Festlegen von Stammdaten
- Bearbeitung von Stammdaten via User-Ansicht
- Bearbeitung von Stammdaten via Admin-Ansicht
## Soll Ziele
- Erstellen von User-Dashboard

## Kann Ziele
- Auswählen von Kursen
- Guthaben einsehen/verwalten
- Mitgliedschaftsverwaltung

## 2. Anwendungsfalldiagramm
### 2.1 Anwendungsfalldiagramm - User-Sicht
![Kundenverwaltung_1](https://github.com/FS223/miniprojekt/assets/147699780/c5385683-8dae-4f11-a7ae-f7e648e2c2d1)

### 2.2 Anwendungsfalldiagramm - Admin-Sicht
![Kundenverwaltung_2](https://github.com/FS223/miniprojekt/assets/147699780/aed1707e-59b2-4431-a568-c7f3532e9b5d)


## 3. Skizze der Benutzerführung
[Hier zeichnest du eine einfache Skizze der Benutzeroberfläche und erklärst kurz die Navigation und die Interaktionsmöglichkeiten für den Benutzer.]

## 4. Testplan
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

## 5. Darstellung des geplanten Systems
### Klassendiagramm/ERM:
[Hier fügst du das Klassendiagramm oder das Entity-Relationship-Modell ein, das die Struktur und Beziehungen der Systemkomponenten zeigt.]
![Klassendiagramm](https://github.com/FS223/miniprojekt/assets/108408420/cd284f4f-70ea-4fc6-a55c-9b0ece821a40)

### Schnittstellenbeschreibung:
[Hier beschreibst du die geplanten Schnittstellen und Methoden des Systems, die verwendet werden sollen, um auf die Funktionalitäten zuzugreifen.]

### Grobalgorithmus:
[Wenn nötig, füge hier den Grobalgorithmus der Kernalgorithmen als Pseudo-Code, PAP, Struktogramm oder Aktivitätsdiagramm ein.]
