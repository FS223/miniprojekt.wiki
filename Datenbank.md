# Mini-Pflichtenheft: Entwicklung einer datenbankbasierten Verwaltungssoftware für ein Fitnessstudio

## 1. Problemstellung und Anforderungen
## Problemstellung:
Das Fitnessstudio benötigt eine effiziente Verwaltungssoftware, um seine betrieblichen Abläufe zu optimieren und Ressourcen effektiver zu verwalten.

## Anforderungen:

### Muss-Ziele:

1. Gewährleistung der Einhaltung aller Datenschutzbestimmungen und Sicherheitsstandards bei der Erfassung und Verwaltung von Kundendaten.
2. Fehlerfreie Abwicklung aller Zahlungen und Rechnungsstellung gemäß den geltenden gesetzlichen Vorschriften.
3. Minimierung von Ausfallzeiten durch präventive Wartung und schnelle Reparaturen auf weniger als 5% pro Monat.
4. Aufsetzen einer funktionalen Datenbank
5. Bereitstellen der Schnittstelle für die Benutzerauthentifizierung

### Soll-Ziele:

1. Sicherstellung, dass 95% der Kundendaten korrekt und vollständig erfasst und in der Datenbank verwaltet werden, bis zum Ende des laufenden Jahres.
2. Automatisierung der Rechnungsstellung und Zahlungsabwicklung für mindestens 80% der Kunden bis zum Ende des laufenden Quartals.
3. Jede Abteilung soll spezifische Rollen/Rechte auf der Datenbank haben

### Kann-Ziele:

1. Integration einer sicheren Online-Zahlungsplattform bis zum Ende des nächsten Monats.
2. Einrichtung einer digitalen Plattform zur Verwaltung von Mitarbeiterdaten bis zum Ende des nächsten Monats.
3. Erstellung eines vorläufigen Kursplans für die nächsten drei Monate innerhalb der nächsten zwei Wochen.
4. Abspeichern sensibler Daten in gehashter Form

## 2. Datenbankmodell
![](https://github.com/FS223/miniprojekt/blob/main/Datenmodell.png)

## 3. Testplan
Unten aufzufinden sind Funktionen und wie wir deren Funktionalität testen können.
| Was                                                             | Funktionalität       | Testmethode    | Erwarteter Ausgang                                                                                |
|-----------------------------------------------------------------|----------------------|----------------|---------------------------------------------------------------------------------------------------|
| Datenbank-Setup | Datenbank installieren | Manuelle Installation | Die Datenbank wird installiert |        
| Dateneingabe und -speicherung | Sicherstellen, dass Daten in die entsprechenden Tabellen gespeichert werden| Manuelle SQL-Abfragen | Alle Daten werden richtig abgespeichert                                            |
| Datenabfrage und -aktualisierung          | Korrekte Abfrage von Datensätzen   | Verwendung von SQL-Abfragen zur Überprüfung der Datenintegrität und -konsistenz. | Die Datensätze werden korrekt ausgegeben                        |
| Datenintegrität und -konsistenz | Referenzielle Integrität zwischen Tabellen sicherstellen | Automatisierte Tests zur Automatisierung wiederkehrender Aufgaben und Identifizierung von Fehlern können eingesetzt werden. | Die Daten sind integer |

## 4. Organisatorisches und Technisches Umfeld
Zur Organisation wird ein GitHub Repository verwendet indem sowohl die Zwischenstände der Applikation, als auch die Rahmenbedingungen und organisatorischen Informationen gespeichert werden. Die Entwicklung der Datenbank wird in Microsoft Visual Studio durchgeführt.

### Entwicklung:
* Visual Studio (Code)
* C#
* PostgreSQL
### Organisation:
* GitHub
### Schnittstellenbeschreibung:
* Als Schnittstelle nutzen wir eine PostgreSQL Datenbank, in der unsere Tabellen liegen. 

