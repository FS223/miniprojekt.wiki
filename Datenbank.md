# Mini-Pflichtenheft: Entwicklung einer datenbankbasierten Verwaltungssoftware für ein Fitnessstudio

## 1. Problemstellung und Anforderungen
### Problemstellung:
Das Fitnessstudio benötigt eine effiziente Verwaltungssoftware, um seine betrieblichen Abläufe zu optimieren und Ressourcen effektiver zu verwalten.

### Anforderungen:
- Erfassung und Verwaltung von Kundendaten
- Abwicklung von Zahlungen und Rechnungsstellung
- Inventarisierung und Wartung von Fitnessgeräten
- Analyse von Trainingsdaten und Mitgliederstatistiken
- Verwaltung von Mitarbeiterdaten und Arbeitszeiten
- Planung und Organisation von Kursen und Workshops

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

## 5. Darstellung des geplanten Systems
### Klassendiagramm/ERM:
Ein Klassendiagramm oder Entity-Relationship-Modell wird erstellt, um die Struktur und Beziehungen der Systemkomponenten zu zeigen.

### Organisatorisches und Technisches Umfeld
Zur Organisation wird ein GitHub Repository verwendet indem sowohl die Zwischenstände der Applikation, als auch die Rahmenbedingungen und organisatorischen Informationen gespeichert werden. Die Entwicklung der C# WPF-Anwendung wird in Microsoft Visual Studio durchgeführt.

## Entwicklung:
* Visual Studio (Code)
* C#
### Organisation:
* GitHub
### Schnittstellenbeschreibung:
* Als Schnittstelle nutzen wir eine PostgreSQL Datenbank, in der unsere Tabellen liegen. Außerdem gibt es die User-Eingaben der Mitarbeiter und Administratoren, die wir bei der Erstellung neuer Fitnesskurse benötigen. 
### Grobalgorithmus:
* Bei Bedarf wird der Grobalgorithmus der Kernalgorithmen als Pseudo-Code, PAP, Struktogramm oder Aktivitätsdiagramm dargestellt.
