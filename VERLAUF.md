# Projektverlauf des Ticketsystems

**Stand 27. November 2026.** Dieser Verlauf dokumentiert die bereitgestellten Pakete und die Entscheidungen für das PHP-Ticketportal von IT-Service Waxenberger. Die Git-Historie enthält die erhaltenen Quellstände. Frühere Pakete und Tests sind hier zusammengefasst.

## 1. Vom ersten ServiceDesk zum eigenen PHP-Portal

Das erste ServiceDesk entstand als gehostete Anwendung mit eigener Datenhaltung. Für den Betrieb auf dem eigenen netcup-Webspace entstand anschließend ein separates PHP-Portal mit SQLite. Kunden schicken Anfragen per E-Mail an das Ticketpostfach. Der geplante PHP-Job importiert neue Nachrichten per verschlüsseltem IMAP und sendet per authentifiziertem SMTP eine Eingangsbestätigung mit Ticketnummer und persönlichem Anmeldelink. Ticketnummern haben das Format `T-0001`.

Der Webroot zeigt auf `public/`. Konfiguration, Mailjob und Datenbank liegen in `private/`. Die Kunden sehen anhand ihrer Absenderadresse nur eigene Tickets. Über **Verwaltung** fordert der Admin seinen Einmal-Link an und kann Tickets anlegen, suchen, filtern, bearbeiten oder löschen. Priorität, Fälligkeit und interne Notizen sind der Verwaltung vorbehalten.

Erste Pakete waren `Waxenberger-Ticketportal.zip` und `Waxenberger-Ticketportal-Netcup.zip`.

## 2. Anpassungen für netcup

Die geplante Aufgabe wurde zunächst mit `--check` geprüft. Damit ließen sich die PHP-Version der Aufgabe und fehlende Module feststellen. Die PHP-IMAP-Erweiterung stand bei der gewählten Hosting-Konfiguration nicht zur Verfügung. Das IMAP-Update ersetzte sie durch einen direkten IMAP/TLS-Client. Der mitgelieferte MIME-Parser übernimmt Nachrichtentext und kennzeichnet Anhänge, die im Mailpostfach bleiben.

Die überarbeitete Startseite führt getrennt zu neuen Anfragen und bestehenden Tickets. `--setup` richtet die Datenbank ein. `--init` merkt sich bei einer Neuinstallation den aktuellen Stand des Postfachs. Die laufende Aufgabe `private/worker.php` verwendet ein leeres Argumentfeld.

Pakete dieser Phase waren `Waxenberger-Netcup-IMAP-Update.zip` und `Waxenberger-Ticketportal-Update.zip`.

## 3. Adminbenachrichtigungen, Ticketverlauf und Auswertung

Das Portal verschickte zuerst nur die Eingangsbestätigung. Das nächste Update ergänzte beim Import einer neuen Anfrage eine separate Benachrichtigung an die konfigurierte Admin-Adresse.

Kunden und Verwaltung bekamen einen gemeinsamen Kommentarverlauf. Kunden können eigene Tickets auf **Erledigt** setzen. Die Verwaltung kann sie wieder öffnen. Die Adminansicht **Bearbeitungszeiten** misst die verstrichene Zeit vom Eingang bis zum Schließen und zeigt den Durchschnitt sowie die letzten 25 Messungen. Bei Wiedereröffnung zählt das erneute Schließen. Bereits erledigte Tickets ohne gespeicherten Schließzeitpunkt werden separat gezählt.

Das Paket `Waxenberger-Ticketportal-Ticketverlauf-und-Auswertung.zip` erweiterte die bestehende Datenbank beim nächsten Aufruf automatisch.

## 4. Fehlersuche beim Adminzugang

Bei der SMTP-Diagnose wurden zwei Abschnitte getrennt geprüft. Die lokale Kopie im netcup-Postfach bestätigte die Zustellung bis zur Admin-Adresse. Für die Weiterleitung an das externe Postfach lieferte `--test-mail` die Versandzeit, Absender, Empfänger und Message-ID. Die SMTP-Annahme zeigte, dass der Server die Nachricht zur Zustellung übernommen hatte.

Der Test mit einer angehaltenen Versandwarteschlange zeigte, dass das Formular keinen weiteren Admin-Link angelegt hatte. Die Diagnose bestätigte sieben Anfragen im aktiven Stundenfenster bei einem Limit von fünf pro Adresse. Das Limit schützt das öffentliche Formular vor Serienanfragen. Das Portal zeigt aus Datenschutzgründen bei gültigen und abgelehnten Anfragen dieselbe Meldung.

Für den Hosting-Administrator kam `private/admin-login.php` hinzu:

- `--status` zeigt die konfigurierte Portal- und Admin-Adresse sowie das aktuelle Anfragelimit.
- `--send` sendet über die geplante PHP-Aufgabe einen persönlichen Admin-Einmal-Link an die konfigurierte Adresse und gibt die Message-ID aus. Dieser Wiederherstellungsweg wurde auf dem Webspace erfolgreich verwendet.

Das Hilfsskript wurde als `Waxenberger-Admin-Anmeldelink.zip` bereitgestellt und später in das Vollpaket übernommen.

## 5. Von der Domainansicht zur manuellen Kundenzuordnung

Das erste Admin-Update zur Gruppierung fasste Tickets nach exakter Absenderdomain zusammen. Im Paket `Waxenberger-Ticketportal-Kundendomains.zip` führte die Liste über die Domain zu den passenden Tickets.

Die Anforderung wurde anschließend konkretisiert. Die Domain soll eine mögliche Zuordnung vorschlagen, während die Verwaltung den tatsächlichen Kunden auswählt. Im Ticket kann der Admin unter **Kundenzuordnung** einen vorhandenen Kunden auswählen, einen neuen anlegen oder die Zuordnung entfernen. Die Domain liefert Vorschläge aus früheren Zuordnungen. **Nach Kunden gruppieren** verwendet die gespeicherte Auswahl. Bestehende Tickets erscheinen zunächst unter **Ohne Kundenzuordnung**.

Ab diesem Stand werden vollständige netcup-ZIPs für Neuinstallation und Update mit PHP-Abhängigkeiten erstellt. Das Vollpaket enthält auch das Original-Favicon der Firmenwebsite. Die bestehende Konfiguration und Ticketdaten bleiben beim Update auf dem Webspace.

Paket: `Waxenberger-Ticketportal-Vollpaket.zip`.

## 6. Kommentarbenachrichtigungen und direkte E-Mail-Antworten

Ein neuer Verwaltungskommentar löst eine E-Mail an die ursprüngliche Absenderadresse des Tickets aus. Sie enthält die Ticketnummer, den Kommentar und den Link zum Portal. Antwortet der Kunde von derselben Adresse mit **Antworten** im Mailprogramm, ordnet der Mailjob die E-Mail anhand der Nachrichtenreferenz dem Ticket zu. Die Antwort erscheint genau einmal im Kommentarverlauf. Bei erledigten Tickets bleibt der Status erhalten.

Die Zuordnung gilt auch für Eingangsbestätigungen, die ab diesem Update verschickt werden. Ein neuer Verwaltungskommentar ermöglicht bei älteren Tickets eine Antwort im bestehenden Verlauf. Reguläre Nachrichten ohne passende Referenz und Absenderadresse werden als neue Tickets angelegt.

Lokal geprüft wurden Datenbankmigration, Versand über SMTP, Import über IMAP, Zuordnung und Deduplizierung, automatische Antworten, Absendertrennung sowie Antworten auf erledigte Tickets.

Paket: `Waxenberger-Ticketportal-Vollpaket-Mailantworten.zip`.

## 7. E-Mail bei Statusänderungen

Bei einem tatsächlichen Wechsel erhält der Kunde eine E-Mail mit Ticketnummer, bisherigem und neuem Status sowie Portal-Link. Ein reines Speichern ohne Statuswechsel und die erste Statusvergabe beim Erstellen eines Tickets lösen keine Statusmail aus. Der Versand erfasst auch das Schließen durch den Kunden und das Wiederöffnen durch die Verwaltung.

Die Statusmail verwendet dieselbe Warteschlange und Nachrichtenreferenz wie Kommentarbenachrichtigungen. Antworten von der ursprünglichen Absenderadresse landen als Kommentar im selben Ticket. Der lokale Test deckte die Migration, die Statuswechsel in beiden Portalrollen, den SMTP-Versand und den Rückimport über IMAP ab.

Paket: `Waxenberger-Ticketportal-Vollpaket-Statusmeldungen.zip`.

## 8. HTML-Mails, anpassbare Signatur und Adminbenachrichtigungen

Automatische E-Mails werden mit einer gestalteten HTML-Fassung und einer Textfassung verschickt. Links zum Portal und persönliche Anmeldelinks erscheinen im HTML als Schaltflächen. Im Adminbereich **E-Mail-Signatur** lässt sich der mehrzeilige Signaturtext für beide Fassungen pflegen. Die Signatur wird in der vorhandenen SQLite-Datenbank gespeichert.

Der Admin erhält zusätzlich Nachrichten bei Kundenkommentaren aus dem Portal oder per E-Mail und beim Schließen eines Tickets durch den Kunden. Der Versand läuft weiter über die gemeinsame Warteschlange.

Lokal geprüft wurden Datenbankmigration, geschütztes Speichern der Signatur, beide MIME-Fassungen, der klickbare Anmeldelink und die unterschiedlichen Empfänger bei Kundenaktionen.

Paket: `Waxenberger-Ticketportal-Vollpaket-HTML-Mails.zip`.

## 9. Ticketverlauf als Konversation

Die Ticketdetailseite zeigt die erste Anfrage und die Antworten chronologisch als Konversation. Beiträge von Kunde und IT-Service lassen sich an der Position und Kennzeichnung erkennen. Das Antwortfeld schließt sich an die Nachrichten an. Die Verwaltung öffnet die Ticketfelder über **Ticket bearbeiten**.

Typische Zitatblöcke aus E-Mail-Antworten erscheinen eingeklappt, auch bei bereits gespeicherten Beiträgen. Dazu gehören Blöcke mit Absender, Versanddatum, Empfänger und Betreff. Adminbenachrichtigungen zu Kundenantworten enthalten den Antworttext.

Das Folgeupdate reduziert Leerzeilen im aufgeklappten E-Mail-Zitat. Zusammengehörige Mail-Kopfzeilen stehen direkt untereinander. Absätze bleiben erhalten. Die Formatierung wird für die Anzeige berechnet und die gespeicherten Kommentare bleiben erhalten.

Paket: `Waxenberger-Ticketportal-Vollpaket-Kompakter-Mailverlauf.zip`.

## 10. Bekannte Absender, Statusgruppen und neue Tickets

Eine manuelle Kundenzuordnung merkt sich die genaue Absenderadresse für künftige Tickets. Die Datenbank übernimmt eindeutige frühere Zuordnungen. Bei widersprüchlichen Zuordnungen gilt die nächste manuelle Entscheidung. Ein neuer Kontakt derselben Domain erhält weiterhin nur einen Domain-Hinweis.

Die Ticketlisten sortieren nach Status. Die Verwaltung kann zwischen allen Tickets, der Kundengruppierung und der Ansicht **Neue Tickets** wechseln. Seit dem Update per E-Mail importierte Tickets zählen als neu, bis sie in der Verwaltung geöffnet werden. Antworten in bestehenden Tickets ergänzen die Konversation.

Der lokale Test deckte die Migration, uneindeutige Altzuordnungen, importierte und manuell angelegte Tickets sowie Statusgruppen, Filter und Neu-Markierungen ab.

Die HTML-Fassung von Statusmails enthält das eingebettete Firmenlogo. Die Textfassung bleibt verfügbar.

Paket: `Waxenberger-Ticketportal-Vollpaket-Kunden-Status-Logo.zip`.

## 11. Inhalt in Admin-Mails

Die Adminbenachrichtigung für neue Tickets enthält Absender, Betreff und übernommenen Nachrichtentext sowie einen Link zum Ticket. Sie weist auf Anhänge in der Original-E-Mail hin. Admin-Mails zu Kundenkommentaren enthalten den neuen Beitrag aus dem Portal oder aus der E-Mail-Antwort. Der zitierte E-Mail-Verlauf bleibt im Ticket aufklappbar.

Der lokale SMTP-Test prüfte den Inhalt in HTML und Text für neue Tickets, Portal-Kommentare und E-Mail-Antworten.

Paket: `Waxenberger-Ticketportal-Vollpaket-Admin-Mails.zip`.

## 12. Abschlussanzeige und Bearbeitung oberhalb der Konversation

Erledigte Tickets zeigen einen grünen Ticketkopf und ein Abzeichen mit Haken. Ein vorhandener Abschlusszeitpunkt erscheint unter dem Betreff. In der Verwaltung befindet sich **Ticket bearbeiten** direkt oberhalb der Konversation.

Der lokale Test prüfte abgeschlossene, ältere und wieder geöffnete Tickets sowie die Rollen und das Bearbeitungsformular.

Paket: `Waxenberger-Ticketportal-Vollpaket-Erledigt.zip`.

## 13. Gemeinsame Ticketansicht und Statusverlauf

Die Verwaltung sieht Status, Priorität und Fälligkeit dauerhaft oberhalb der Konversation. Kundenzuordnung und interne Notiz lassen sich separat öffnen. Das Löschen eines Tickets erfolgt weiterhin nach Bestätigung.

Die Konversation enthält die erste Anfrage, alle Antworten und die Statuswechsel in chronologischer Reihenfolge. Neue Wechsel speichern Zeitpunkt, alten und neuen Status sowie die Rolle. Der Abschluss erscheint mit grünem Haken. Beim Update werden vorhandene Abschlussdaten übernommen. Frühere Statuswechsel ohne gespeicherte Historie können nicht ergänzt werden.

Die lokalen Portaltests prüften Migration, Verwaltungsfelder, Kundensicht, Statuswechsel in beiden Rollen, Wiederöffnen, alte Abschlussdaten und den Fortbestand der Historie nach Versand der Benachrichtigungen.

Paket: `Waxenberger-Ticketportal-Vollpaket-Statusverlauf.zip`.

## 14. Kundenkommentar beim Statuswechsel und sichtbare Neu-Markierung

Die Verwaltung kann beim Speichern einer Statusänderung einen optionalen Kundenkommentar angeben. Der Kunde erhält den Kommentar in derselben Statusmail. Der Beitrag erscheint auch in der Konversation. Status, Kommentar und Versandauftrag werden gemeinsam gespeichert.

Die Kennzeichnung **Neu** in der Ticketübersicht verwendet dunkelblauen Hintergrund und weiße Schrift.

Paket: `Waxenberger-Ticketportal-Vollpaket-Statuskommentar.zip`.

## 15. Abschlussreihenfolge und Statusfarben in E-Mails

Ein Abschlusskommentar steht im Verlauf vor dem grünen Erledigt-Eintrag. Antworten, die später eingehen, erscheinen weiterhin zu ihrem tatsächlichen Zeitpunkt.

Die HTML-Statusmail kennzeichnet Offen blau, In Arbeit violett, Wartet bernsteinfarben und Erledigt grün mit Haken. Logo, Textfassung und Antwortzuordnung bleiben verfügbar.

Die Portal- und SMTP-Tests prüften die Reihenfolge, die Kombination von Status und Kommentar sowie die Farben und das eingebettete Logo.

Paket: `Waxenberger-Ticketportal-Vollpaket-Statusfarben.zip`.

## 16. Mailbegrüßung

Nach „Guten Tag,“ beginnen die automatischen Mailtexte in HTML und Text mit einem Kleinbuchstaben.

Paket: `Waxenberger-Ticketportal-Vollpaket-Mailbegrussung.zip`.

## 17. Farbige Statusbereiche

Die Gruppenüberschriften in der Ticketübersicht übernehmen die Farben der Statusmails: Offen blau, In Arbeit violett, Wartet bernsteinfarben und Erledigt grün.

Paket: `Waxenberger-Ticketportal-Vollpaket-Statusbereiche.zip`.

## 18. Zufällige Ticketnummern mit Jahreszahl und Archiv

Neue Tickets erhalten eine eindeutige Zufallsnummer aus Jahreszahl und achtstelliger Zahlenfolge. Das Format lautet beispielsweise `T-2026-58371624`. Die Nummer erscheint in der Übersicht, der Detailansicht, der Auswertung und den zugehörigen E-Mails. Bereits vergebene Nummern bleiben erhalten.

Die Verwaltung kann erledigte Tickets ins Archiv verschieben, dort suchen und sie zurückholen. Beim Wiederöffnen erscheint ein archiviertes Ticket wieder in der normalen Admin-Übersicht. Kunden behalten Zugriff auf ihre eigenen archivierten Tickets.

Lokal geprüft wurden Datenbankmigration, manuelle Anlage und Import, Nummern in Portal und E-Mails, die Suche nach alten und neuen Nummern sowie Archivieren, Wiederherstellen und Wiederöffnen.

Paket: `Waxenberger-Ticketportal-Vollpaket-Ticketnummern-und-Archiv.zip`.

## 19. Vierstellige Zufallsnummer mit Jahreszahl

Für neue Tickets lautet das Format jetzt beispielsweise `T-2026-5837`. Alle bereits vergebenen Nummern bleiben gültig. Die Anwendung wählt zufällig aus den freien vierstelligen Folgen des jeweiligen Jahres.

Paket: `Waxenberger-Ticketportal-Vollpaket-Vierstellige-Ticketnummern.zip`.

## 20. Wiederöffnen, Dateianhänge und Datensicherung

Kunden können eigene erledigte Tickets mit Begründung auf **Wieder geöffnet** setzen. Die Konversation zeigt den Statuswechsel und die Begründung. Kunde und Verwaltung erhalten eine Statusmail. Ein zuvor archiviertes Ticket kehrt dabei in die reguläre Übersicht zurück.

Portal und Verwaltung speichern Dateien und Bildvorschauen in der Konversation. Der E-Mail-Import übernimmt auch Anhänge und eingebettete Bilder aus neuen Nachrichten und Antworten. Downloads sind auf die Verwaltung und die Inhaber der jeweiligen Tickets beschränkt.

Die Verwaltung kann eine ZIP-Datensicherung herunterladen und nach Bestätigung wiederherstellen. Der Integrationstest deckt die Migration von Version 8, die Rollenrechte, Statusmails, Upload, Mailimport und den Wiederherstellungsablauf ab.

Paket: `Waxenberger-Ticketportal-Vollpaket-Wiederoeffnen-Anhaenge-Datensicherung.zip`.

## 21. Version 1.0.0 und Updates über GitHub

Die erste nummerierte Version zeigt ihren Stand im Portal und im PHP-Worker an. Die Verwaltung kann im Backend den freigegebenen GitHub-Stand prüfen und eine gefundene Version zur Installation freigeben. Die geplante Aufgabe `private/update.php --pending` führt die Anfrage aus. Die bisherige netcup-Installation und die Mail-Aufgabe behalten ihre Einstiegspunkte.

Der Integrationstest verwendet ein lokales Git-Repository und prüft Versionserkennung, Rollenrechte, erneute Freigabe bei geänderter Version, Aktivierung und einen fehlgeschlagenen Installationsversuch.

Paket: `Waxenberger-Ticketportal-Vollpaket-v1.0.0.zip`.

## 22. Version 1.0.1 mit eigener Einstellungsseite

Die Verwaltung bündelt E-Mail-Signatur, Datensicherung und Updates unter **Systemeinstellungen**. Die Funktionsseiten verlinken zurück zu dieser Übersicht. Die Bearbeitungszeiten bleiben über die Ticketverwaltung erreichbar.

Paket: `Waxenberger-Ticketportal-Vollpaket-v1.0.1.zip`.

## 23. Version 1.0.2 mit manuellem GitHub-Update

Ein Klick auf **Auf Updates prüfen** liest den freigegebenen GitHub-Stand und installiert eine neuere Version direkt. Eine vorhandene geplante Aufgabe mit `--pending` führt ab dieser Version keine Updates aus. Die Ergebnisse erscheinen im Backend.

Paket: `Waxenberger-Ticketportal-Vollpaket-v1.0.2.zip`.

## 24. Version 1.0.3 mit HTTPS-Updates und Bild-Lightbox

Der Updater liest den freigegebenen Branch über HTTPS aus dem öffentlichen GitHub-Repository. In der Konversation öffnen Kunden und Verwaltung Bildanhänge per Klick in einer Lightbox. Andere Dateianhänge behalten ihren Downloadlink.

Paket: `Waxenberger-Ticketportal-Vollpaket-v1.0.3.zip`.

## 25. Version 1.0.4 mit zuverlässigerem Admin-Anmeldelink

Die Admin-Adresse wird beim Anfordern des Anmeldelinks ohne Rücksicht auf Groß- und Kleinschreibung verglichen. Eine Eingabe wie `Info@…` vom Smartphone führt damit ebenfalls zum Link. Der Link geht an die Schreibweise aus `private/config.php`.

Der SMTP-Versand darf bis zu 60 statt 20 Sekunden dauern. Beim netcup-Mailserver dauerte eine Testmail 18 Sekunden. Ein Admin-Link über `admin-login.php --send` war zuvor mit cURL 28 abgebrochen.

## Installation und Betrieb

- [README.md](README.md) beschreibt Voraussetzungen, Neuinstallation, Update und Bedienung.
- [NETCUP.md](NETCUP.md) enthält die Einrichtung im Webhosting Control Panel.
- Die PHP-Abhängigkeiten sind im netcup-Vollpaket enthalten. Für einen Git-Checkout liefert `private/composer.lock` die Versionen.
- Die Dateien `private/config.php` und `private/data/` gehören zur laufenden Installation. Die Git-Fassung enthält eine Konfigurationsvorlage und das Datenbankschema.
