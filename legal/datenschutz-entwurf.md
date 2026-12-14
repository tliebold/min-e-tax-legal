# Datenschutzerklärung – Entwurf

> **Noch nicht veröffentlichen.** Dieser Entwurf beruht auf einer ersten Sichtung des Quellcodes und der Angaben zum Projekt. Vor Veröffentlichung müssen Anbieter, Android-Build, Bibliotheken, Google-Play-Verarbeitung und Betriebssystem-Backups abschließend geprüft werden. Alle Platzhalter müssen ersetzt werden.

**Stand:** [Datum]  
**App:** Min E Tax  
**Verantwortlicher:** [Vollständiger Name / Unternehmen und ladungsfähige Anschrift]  
**Datenschutzkontakt:** [öffentliche E-Mail-Adresse]

## 1. Was Min E Tax lokal verarbeitet

Min E Tax ist eine Rechnungsanwendung ohne Benutzerkonto und ohne Synchronisierung mit einem Server des Anbieters. Die App speichert die für ihre Funktionen eingegebenen Informationen lokal auf dem Gerät. Dazu können insbesondere gehören:

- Angaben zum Rechnungsaussteller und zu Kunden
- Rechnungsentwürfe und festgeschriebene Rechnungen
- Produkte, Preislisten, Vorlagen und Steuereinstellungen
- erzeugte Rechnungsdateien, etwa PDF-, XML- und ZUGFeRD-Dateien

Diese Angaben können personenbezogene Daten enthalten, zum Beispiel Namen, Anschriften, Kontaktdaten und Rechnungsinformationen von Geschäftspartnern. Der Anbieter erhält durch die App keinen Zugriff auf diese lokalen Inhalte.

## 2. Keine App-Telemetrie oder Online-Synchronisierung

Nach der derzeitigen Projektkonfiguration verwendet die App keine Konten, Werbe- oder Analyse-SDKs und keinen Synchronisierungsdienst des Anbieters. Die Rechnungs- und Kundendaten werden nicht an einen Server des Anbieters übertragen.

Diese Aussage gilt nur, solange der veröffentlichte Build und alle eingebundenen Komponenten dem geprüften Stand entsprechen. Vor einem Update wird geprüft, ob neue Bibliotheken oder Funktionen Daten erheben oder übermitteln.

## 3. Teilen und Exportieren

Wenn Nutzer eine Rechnungsdatei über die Teilen-Funktion an eine andere App übergeben, wählen sie das Ziel selbst aus. Ab der Übergabe kann die ausgewählte App oder der jeweilige Anbieter die Datei nach eigenen Bedingungen verarbeiten. Bitte vor dem Teilen prüfen, welche Daten die Datei enthält und wer sie erhält.

## 4. Betriebssystem und Gerätesicherungen

Die App benötigt Android-Systemfunktionen für Dateizugriff und Teilen. Gerätesicherungen können abhängig von Android, Geräteeinstellungen und Sicherungsdiensten Daten der App erfassen. Der Anbieter steuert solche Betriebssystem- oder Sicherungsdienste nicht. Diese Angabe muss vor Veröffentlichung anhand der endgültigen Android-Konfiguration verifiziert werden.

## 5. Kauf und Download über Google Play

Bei einem kostenpflichtigen Download werden Kauf und Zahlung über Google Play angeboten. Google verarbeitet dabei Konto-, Zahlungs- und Transaktionsdaten nach den eigenen Datenschutzinformationen und Vertragsbedingungen. Die App selbst fragt keine Zahlungsdaten ab.

Google Play kann dem Entwickler begrenzte Verkaufs- und Installationsberichte bereitstellen. Vor Veröffentlichung ist zu prüfen und hier zu beschreiben, welche Berichte im konkreten Entwicklerkonto verfügbar sind und ob daraus personenbezogene Daten hervorgehen.

## 6. Speicherdauer und Löschen

Die lokalen Arbeitsdaten bleiben auf dem Gerät, bis sie in der App oder über Geräteeinstellungen gelöscht werden. Exportierte Kopien bleiben am gewählten Speicherort oder in der Ziel-App erhalten, bis sie dort gelöscht werden. Gerätesicherungen können gesonderte Löschfristen haben.

Es gibt kein App-Benutzerkonto, das beim Anbieter gelöscht werden könnte. Der Anbieter kann lokale Rechnungsdaten nicht aus der Ferne löschen, weil er auf sie keinen Zugriff hat.

## 7. Rechtsgrundlagen und Betroffenenrechte

Die konkrete datenschutzrechtliche Rollenverteilung für die lokale Verarbeitung hängt davon ab, wer Min E Tax verwendet und zu welchem Zweck. Der Anbieter verarbeitet nach der derzeitigen Architektur keine Rechnungs- oder Kundendaten aus dem lokalen Arbeitsbestand. Dieser Abschnitt muss vor Veröffentlichung rechtlich geprüft und für Website-/Supportkontakte sowie Google-Play-Berichte vervollständigt werden.

Anfragen zu personenbezogenen Daten, die der Anbieter tatsächlich verarbeitet, können an [Datenschutzkontakt] gerichtet werden. Betroffene können sich außerdem bei einer Datenschutzaufsichtsbehörde beschweren.

## 8. Kontakt

Fragen zum Datenschutz: [öffentliche E-Mail-Adresse des Anbieters]

## Vor Freigabe prüfen

- tatsächliche Datenflüsse des signierten Android-Release-Builds und aller SDKs
- Dateisicherung und Android-Backup-Konfiguration
- Google Play-Zahlungs-, Verkaufs- und Installationsberichte
- Support-E-Mail, verantwortliche Stelle, Rechtsgrundlagen und Betroffenenrechte
- Übereinstimmung mit Play-Console-Datensicherheitserklärung
