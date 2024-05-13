# Mini-Pflichtenheft: Entwicklung einer datenbankbasierten Verwaltungssoftware für ein Fitnessstudio

## 1. Problemstellung und Anforderungen
## Problemstellung:
Das Fitnessstudio benötigt eine effiziente Verwaltungssoftware, um seine betrieblichen Abläufe zu optimieren und Ressourcen effektiver zu verwalten.

## Anforderungen:
### Soll-Ziele:

1. Sicherstellung, dass 95% der Kundendaten korrekt und vollständig erfasst und in der Datenbank verwaltet werden, bis zum Ende des laufenden Jahres.
2. Automatisierung der Rechnungsstellung und Zahlungsabwicklung für mindestens 80% der Kunden bis zum Ende des laufenden Quartals.
3. Implementierung eines Wartungsplans, der sicherstellt, dass alle Fitnessgeräte regelmäßig gewartet und in gutem Zustand gehalten werden, bis zum Ende des laufenden Quartals.
4. Analyse und Berichterstattung über Mitgliederaktivitäten und -fortschritte auf monatlicher Basis bis zum Ende des laufenden Quartals.
5. Überwachung und Verwaltung der Arbeitszeiten aller Mitarbeiter mittels Zeiterfassungssystem bis zum Ende des laufenden Quartals.
6. Organisation von mindestens zwei neuen Workshops oder Kursen pro Quartal, basierend auf Kundenfeedback und Markttrends.
### Muss-Ziele:

1. Gewährleistung der Einhaltung aller Datenschutzbestimmungen und Sicherheitsstandards bei der Erfassung und Verwaltung von Kundendaten.
2. Fehlerfreie Abwicklung aller Zahlungen und Rechnungsstellung gemäß den geltenden gesetzlichen Vorschriften.
3. Minimierung von Ausfallzeiten durch präventive Wartung und schnelle Reparaturen auf weniger als 5% pro Monat.
4. Identifizierung von Trends und Mustern in den Trainingsdaten zur Optimierung der Mitgliedererfahrung und -ergebnisse.
5.Einhaltung aller arbeitsrechtlichen Vorschriften und Gewährleistung eines transparenten und gerechten Arbeitszeitmanagements.
6. Sicherstellung einer reibungslosen Durchführung aller Kurse und Workshops unter Berücksichtigung der Bedürfnisse und Interessen der Teilnehmer.
### Kann-Ziele:

1. Implementierung eines benutzerfreundlichen Systems zur Erfassung und Aktualisierung von Kundendaten bis zum Ende des nächsten Quartals.
2. Integration einer sicheren Online-Zahlungsplattform bis zum Ende des nächsten Monats.
3. Einrichtung einer digitalen Plattform zur Verwaltung von Mitarbeiterdaten bis zum Ende des nächsten Monats.
4. Erstellung eines vorläufigen Kursplans für die nächsten drei Monate innerhalb der nächsten zwei Wochen.

## 2. Datenbankmodell
![](https://github.com/FS223/miniprojekt/blob/main/Datenbankmodell.png)

## 3. Skizze der Benutzerführung
Eine einfache Skizze der Benutzeroberfläche wird erstellt, um die Navigation und Interaktionsmöglichkeiten für den Benutzer zu veranschaulichen.

## 4. Testplan
Unten aufzufinden sind Funktionen und wie wir deren Funktionalität testen können.
| Was                                                             | Funktionalität       | Testmethode    | Erwarteter Ausgang                                                                                |
|-----------------------------------------------------------------|----------------------|----------------|---------------------------------------------------------------------------------------------------|
| Datenbank-Setup | Datenbank installieren | Manuelle Installation | Die Datenbank wird installiert |        
| Dateneingabe und -speicherung | Sicherstellen, dass Daten in die entsprechenden Tabellen gespeichert werden| Manuelle SQL-Abfragen | Alle Daten werden richtig abgespeichert                                            |
| Datenabfrage und -aktualisierung          | Korrekte Abfrage von Datensätzen   | Verwendung von SQL-Abfragen zur Überprüfung der Datenintegrität und -konsistenz. | Die Datensätze werden korrekt ausgegeben                        |
| Datenintegrität und -konsistenz | Referenzielle Integrität zwischen Tabellen sicherstellen | Automatisierte Tests zur Automatisierung wiederkehrender Aufgaben und Identifizierung von Fehlern können eingesetzt werden. | Die Daten sind integer |

### Organisatorisches und Technisches Umfeld
Zur Organisation wird ein GitHub Repository verwendet indem sowohl die Zwischenstände der Applikation, als auch die Rahmenbedingungen und organisatorischen Informationen gespeichert werden. Die Entwicklung der Datenbank wird in Microsoft Visual Studio durchgeführt.

## Entwicklung:
* Visual Studio (Code)
* C#
### Organisation:
* GitHub
### Schnittstellenbeschreibung:
* Als Schnittstelle nutzen wir eine PostgreSQL Datenbank, in der unsere Tabellen liegen. Außerdem gibt es die User-Eingaben der Mitarbeiter und Administratoren, die wir bei der Erstellung neuer Fitnesskurse benötigen. 
### Grobalgorithmus:
* Bei Bedarf wird der Grobalgorithmus der Kernalgorithmen als Pseudo-Code, PAP, Struktogramm oder Aktivitätsdiagramm dargestellt.
