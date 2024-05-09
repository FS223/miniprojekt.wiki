# Mini-Pflichtenheft: [Miniprojekt/Kundenverwaltung]

## 1. Problemstellung und Anforderungen
### Problemstellung:
Das Fitnessstudio „Kraftklub“, welches Deutschland weit in 4 verschiedenen Standorten vertreten ist, benötigt eine Verwaltungssoftware zur generellen Verwaltung ihrer verschiedenen Prozessabläufe. Die Entwicklung diese Software wird vom Auftragnehmer „FS223 GmbH & Co“ übernommen.
Zum derzeitigen Zeitpunkt verwalten die verschiedenen Standorte dezentralisiert die Verwaltung der benannten Prozessabläufe selbstständig.
Das Ziel des Projektes ist es eine effiziente Verwaltungssoftware zu erstellen, aufgrund von welcher betrieblichen Abläufen langfristig optimiert und Ressourcen effektiver verwaltet werden können.
Die Teilanwendung, welche von unserer Untergruppe entwickelt wird behandelt den Themenbereich der Kundenverwaltung.
Dieser Themenbereich beinhaltet die Erfassung der Stammdaten von Kunden und die Verwaltung von Stammdaten aus Sicht des Users, sowie der Admins.
Nicht unter diesen Themenbereich fallend ist die Erstellung einer Login-/Registrierungs-Maske, sowie die ursprüngliche Aufnahme von Login-Daten.

## 2. Anforderungen
Das Fitnessstudio benötigt eine effiziente Verwaltungssoftware, um seine betrieblichen Abläufe zu optimieren und Ressourcen effektiver zu verwalten.
### 2.1 Muss Ziele
- Festlegen von Stammdaten
- Bearbeitung von Stammdaten via User-Ansicht
- Bearbeitung von Stammdaten via Admin-Ansicht
### 2.2 Soll Ziele
- Erstellen von User-Dashboard
- Erstellen von Homepage
- Erstellen von graphischer Oberfläche

### 2.3 Kann Ziele
- Auswählen von Kursen
- Guthaben einsehen/verwalten
- Mitgliedschaftsverwaltung

### 2.4 Abgrenzungskriterien
- Login-/ Registrierungs-Maske für den User erstellen
- Erstellen von Kursen

## 3. Produkteinsatz
### 3.1 Anwendungsbereich
- Kunden-Dashboard: Dem User wird ein Dashboard gestellt, anhand von dem er innerhalb unserer Umgebung, zwischen Seiten navigieren kann.
- Gibt dem User die Möglichkeit, sein persönliches Profil zu verwalten. Dies umfasst Kontaktinformationen, Mitgliedschaftspläne, sowie Zahlungsdetails.
- Stellt den Administratoren Tools zur Verfügung, mit denen sie Mitgliederdaten hinzufügen, verwalten und löschen können.

### 3.2 Zielgruppe
- Die Zielgruppe für die Teilanwendung sind Mitglieder, sowie Mitarbeiter des "Kraftklub" Fitnessstudios

### 3.3 Betriebsbedingungen **(Muss noch bearbeitet werden)**
- Desktop-Anwendung: Die Anwendung ist so entwickelt, dass sie auf Standard Windows PCs läuft und eine benutzerfreundliche Schnittstelle für Mitglieder und Mitarbeiter des Fitnessstudios bietet.
- Prozess zur Genehmigung von Konto-Löschung: Für Fitnessstudio-Mitglieder, die ihre Konten löschen möchten, ist eine administrative Genehmigung erforderlich. Wenn ein Fitnessstudio-Mitglied einen Antrag auf Kontolöschung stellt, fordert das System das admin auf, eine Genehmigung zu erteilen. Nach der Genehmigung wird das Konto des Mitglieds zusammen mit den zugehörigen Daten dauerhaft aus dem System gelöscht.
-Datensynchronisierung: Gewährleistet die Echtzeit-Synchronisation von Mitgliederdaten zwischen Anwendungen und sorgt so für Einheitlichkeit und Genauigkeit.



## 3. Produkteinsatz:

### Anwendungsbereiche:

- Verwaltung der Kundenstammdaten: Erfassung und Bearbeitung von Kundendaten aus der Perspektive des Personals und der Administratoren.
- Dashboard für Benutzer: Bereitstellung eines benutzerfreundlichen Dashboards für die Mitglieder des Fitnessstudios. Hier können sie relevante Informationen wie ihren Mitgliedschaftsstatus oder gebuchte Kurse einsehen.
- Homepage: Integration einer Homepage, die den Mitgliedern Informationen über das Fitnessstudio, Kursangebote, Öffnungszeiten usw. bietet.
- Graphische Benutzeroberfläche: Bereitstellung einer intuitiven Oberfläche für das Personal und die Mitglieder, um einfach mit der Anwendung zu interagieren und relevante Informationen abzurufen.

### Zielgruppen:

- Personal des Fitnessstudios: Administratoren und Mitarbeiter, die für die Verwaltung der Kundendaten und betrieblichen Abläufe verantwortlich sind.
- Mitglieder des Fitnessstudios: Personen, die Mitglieder im Fitnessstudio sind und die Anwendung nutzen, um sich für Kurse anzumelden, ihren Kontostand einzusehen oder ihre persönlichen Daten zu aktualisieren.

### Betriebsbedingungen:

- Die Anwendung wird an verschiedenen Standorten des Fitnessstudios "Kraftklub" in Deutschland eingesetzt.
- Sie läuft auf Desktop-Computern oder Laptops, die vom Personal des Fitnessstudios verwendet werden.
- Mitglieder können die Anwendung über eigene Terminals im Fitnessstudio nutzen.

##### Prozess zur Genehmigung von Konto-Löschung:

Für Fitnessstudio-Mitglieder, die ihre Konten löschen möchten, ist eine administrative Genehmigung erforderlich. Wenn ein Fitnessstudio-Mitglied einen Antrag auf Kontolöschung stellt, fordert das System das Administratorpersonal auf, eine Genehmigung zu erteilen. Nach der Genehmigung wird das Konto des Mitglieds zusammen mit den zugehörigen Daten dauerhaft aus dem System gelöscht.

##### Datensynchronisierung:

Gewährleistet die Echtzeit-Synchronisation von Mitgliederdaten zwischen Anwendungen und sorgt so für Einheitlichkeit und Genauigkeit.








## 4. Anwendungsfalldiagramm
### 4.1 Anwendungsfalldiagramm - User-Sicht
![Kundenverwaltung_1](https://github.com/FS223/miniprojekt/assets/147699780/c5385683-8dae-4f11-a7ae-f7e648e2c2d1)

### 4.2 Anwendungsfalldiagramm - Admin-Sicht
![Kundenverwaltung_2](https://github.com/FS223/miniprojekt/assets/147699780/aed1707e-59b2-4431-a568-c7f3532e9b5d)


## 5. Skizze der Benutzerführung
[Hier zeichnest du eine einfache Skizze der Benutzeroberfläche und erklärst kurz die Navigation und die Interaktionsmöglichkeiten für den Benutzer.]

## 6. Testplan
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

## 7. Darstellung des geplanten Systems
### Klassendiagramm/ERM:
[Hier fügst du das Klassendiagramm oder das Entity-Relationship-Modell ein, das die Struktur und Beziehungen der Systemkomponenten zeigt.]
![minip drawio](https://github.com/FS223/miniprojekt/assets/108408420/c09af419-3f74-4659-bf72-8b2ddcd25d8f)

### Schnittstellenbeschreibung:
[Hier beschreibst du die geplanten Schnittstellen und Methoden des Systems, die verwendet werden sollen, um auf die Funktionalitäten zuzugreifen.]

### Grobalgorithmus:
[Wenn nötig, füge hier den Grobalgorithmus der Kernalgorithmen als Pseudo-Code, PAP, Struktogramm oder Aktivitätsdiagramm ein.]



```html
<table>
  <tr>
    <th>Qualitätsziel</th>
    <th>Qualitätskriterien</th>
    <th>Qualitätserreichung</th>
    <th>Qualitätskontrolle</th>
  </tr>
  <tr>
    <td>Geringe Ladezeit</td>
    <td>Maximal drei Sekunden bei handelsüblichem Anschluss</td>
    <td>Begrenzte Anzahl sowie Kompression von Bildern und Grafiken</td>
    <td>Aufrufen jeder Unterseite mit Stoppuhr</td>
  </tr>
  <tr>
    <td>Übersichtlichkeit</td>
    <td>Jede Unterseite wird innerhalb von max. zehn Sekunden gefunden</td>
    <td>Flache Struktur (maximal drei Klicks bis zum gesuchten Produkt usw.)</td>
    <td>Tests mit nicht Fachkundigen Personen</td>
  </tr>
  <tr>
    <td>Zuverlässigkeit</td>
    <td>Minimierung von Abstürzen und Fehlern</td>
    <td>Implementierung von Fehlerbehandlungsmechanismen und Protokollierung von Ausnahmen</td>
    <td>Durchführung von Systemtests zur Überprüfung der Stabilität und Fehlerfreiheit, Analyse von Fehlerprotokollen und Ausnahmelogs</td>
  </tr>
</table>
```

