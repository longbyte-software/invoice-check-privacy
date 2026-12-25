# PageSafe PDF - Datenschutzerklärung

PageSafe PDF (in der App „PageSafe“) hieß bis Version 1.0.1 Invoice Check. Es ist dieselbe App.

[English](README.md) · **Deutsch** · [Español](es.md) · [Français](fr.md) · [Italiano](it.md) · [Nederlands](nl.md) · [Polski](pl.md) · [Português](pt.md) · [Tiếng Việt](vi.md) · [日本語](ja.md)

**Herausgeber:** LongByte Software
**Zuletzt aktualisiert:** 25. Dezember 2026
**Kontakt:** longle.152.work@gmail.com

## Ihre Dateien

PageSafe öffnet und ändert Ihre PDFs, Bilder und Rechnungen auf Ihrem Computer. Dateien, Seitentexte, Passwörter, Dateinamen, Ordnernamen, Lieferantennamen, Beträge, Bankverbindungen und Umsatzsteuer-Identifikationsnummern werden niemals irgendwohin gesendet.

Einige Daten werden auf Ihrem Computer im eigenen Ordner der App gespeichert (`%APPDATA%\com.invoicecheck.app`):

- Bankverbindungen, denen Sie pro Lieferant vertraut haben;
- Rechnungsnummern und Summen der von Ihnen geprüften Rechnungen, um Duplikate zu finden;
- wie viele Dateien Sie in diesem Monat geprüft haben (Free-Tarif);
- Ihre Einstellungen;
- die Pfade der zuletzt geöffneten Dateien (als Liste der letzten Dateien angezeigt; Sie können die Liste leeren);
- Unterschriften, die Sie erstellt haben (als Bilder, damit Sie sie wieder verwenden können; Sie können jede in der App entfernen);
- Seiten, die Sie gescannt und noch nicht als PDF gespeichert haben, mit Reihenfolge, Drehung und Zuschnitt, damit ein Absturz sie nicht verlieren kann (im Ordner `scans`). Sie werden gelöscht, wenn Sie das PDF speichern oder den Scan löschen;
- der zuletzt benutzte Scanner mit seinen Einstellungen und Scanner, die Sie per Adresse hinzugefügt haben;
- Kopien von Rechnungsanhängen aus von Ihnen geprüften E-Mails, damit sie angezeigt werden können. Sie werden beim nächsten Start der App gelöscht.

Wenn Sie die App deinstallieren, wird dieser Ordner entfernt.

## Scannen

Das Scannen läuft nur zwischen Ihrem Computer und Ihrem Scanner. Solange die Scan-Ansicht geöffnet ist, fragt die App Windows nach installierten Scannern und Ihr lokales Netzwerk nach vorhandenen Scannern (eine übliche mDNS-Anfrage, die Geräte im selben Netzwerk sehen können). Danach spricht sie direkt mit dem Scanner, den Sie wählen, um seine Fähigkeiten zu lesen, den Scan zu starten und die Seiten zu empfangen.

Die App verbindet sich nur mit Adressen in Ihrem lokalen Netzwerk. Internetadressen lehnt sie ab. Gescannte Seiten gehen vom Scanner auf Ihren Computer und nirgendwo sonst hin. Bevor Sie die Scan-Ansicht öffnen, sucht die App nicht nach Scannern.

## Optionale Online-Prüfung der USt-IdNr. (standardmäßig aus)

Wenn Sie in den Einstellungen „EU-USt-IdNr. online prüfen (VIES)“ („Check EU VAT numbers online (VIES)“) aktivieren, sendet die App die auf einer Rechnung gefundenen Umsatzsteuer-Identifikationsnummern an den VIES-Dienst der Europäischen Kommission, um zu prüfen, ob sie registriert sind. Es wird nichts anderes gesendet: keine Datei, kein Betrag, keine Bankverbindung. Siehe die [VIES-Datenschutzerklärung](https://ec.europa.eu/taxation_customs/vies/).

## Optionale Online-Prüfung der ABN (standardmäßig aus)

Wenn Sie in den Einstellungen „Australische ABN online prüfen (ABN Lookup)“ („Check Australian ABNs online (ABN Lookup)“) aktivieren, sendet die App die auf einer Rechnung gefundenen australischen Geschäftsnummern (Australian Business Numbers) an den Dienst ABN Lookup des Australian Business Register, um zu prüfen, ob sie aktiv sind und zu wem sie gehören. Es wird nichts anderes gesendet. Siehe die [ABN-Lookup-Datenschutzinformationen](https://abr.business.gov.au/).

## Aussehen der Rechnungen

Um zu warnen, wenn eine Rechnung anders aussieht als frühere Rechnungen eines Lieferanten, speichert die App pro Lieferant den Namen des Programms, mit dem jede Rechnung erstellt wurde, die Schriftartnamen und das Papierformat. Diese Daten bleiben im Ordner der App (oder in Ihrem freigegebenen Ordner), wie die übrigen Lieferantendaten.

## Befehlszeile (Pro)

Die Befehlszeile funktioniert wie die App: Sie liest Dateien auf Ihrem Computer und gibt das Ergebnis auf Ihrem Computer aus oder speichert es dort. Sie sendet nichts.

## Freigegebener Ordner (optional)

Wenn Sie in den Einstellungen einen freigegebenen Ordner auswählen, werden vertrauenswürdige Bankverbindungen, der Rechnungsverlauf und Rückruf-Notizen in diesem Ordner gespeichert und nicht nur auf diesem Computer. Wer diesen Ordner öffnen kann, kann sie lesen. Die App lädt den Ordner nirgendwohin hoch; Ihr Synchronisierungsdienst (zum Beispiel OneDrive) tut dies, gemäß seinen eigenen Bedingungen.

## Anonyme Nutzungsdaten (optional, standardmäßig aus)

Die App fragt nach, bevor sie etwas sendet. Wenn Sie zustimmen, sendet sie anonyme Ereignisse wie „eine Prüfung wurde abgeschlossen“, „eine Prüfung ist fehlgeschlagen“, „die Vorschau konnte nicht geöffnet werden“, „ein PDF wurde geöffnet“ (mit der Seitenzahl), „ein Werkzeug wurde benutzt“ (mit dem Namen des Werkzeugs) oder „die App ist in Datei X, Zeile Y abgestürzt“. Sie helfen uns, Probleme zu finden und zu beheben.

Jedes Ereignis kann Folgendes enthalten: den Ereignisnamen, die App-Version, die Windows-Spracheinstellung, eine zufällige Sitzungsnummer, die sich bei jedem Start der App ändert, sowie kurze Codes wie die Ergebnisfarbe, den Dateityp (zum Beispiel `pdf`) oder einen Fehlercode.

Ereignisse enthalten niemals Dateiinhalte, Dateinamen, Pfade, Namen, Beträge, Bank- oder Steuernummern. Die App entfernt vor dem Senden jeden Wert, der nicht wie ein kurzer Code aussieht.

Ereignisse werden an Aptabase ([aptabase.com](https://aptabase.com)) gesendet, gehostet in der EU oder den USA. Aptabase verwendet keine Cookies oder Gerätekennungen.

Sie können dies jederzeit mit dem Schalter „Anonyme Nutzungsdaten senden“ („Send anonymous usage data“) unten links in der App ausschalten.

## Updates

Updates kommen aus dem Microsoft Store. Die App kann beim Store nachfragen, ob ein Update vorhanden ist. Die eigene Datenschutzerklärung von Microsoft gilt dafür.

## Käufe

Käufe laufen über den Microsoft Store. Wir sehen Ihre Zahlungsdaten nicht.

## Feedback

Die Schaltfläche „Feedback“ („Feedback“) öffnet Ihre eigene E-Mail-App, in der Ihre Nachricht, Ihre Sternebewertung, die App-Version und die App-Sprache bereits eingetragen sind. Es wird nichts gesendet, bis Sie in Ihrer E-Mail-App auf „Senden“ klicken. Es wird keine Rechnung und keine Datei angehängt. Wir verwenden Ihre E-Mail-Adresse nur, um Ihnen zu antworten und die App zu verbessern.

Wenn anonyme Nutzungsdaten eingeschaltet sind, erfasst die App außerdem, dass Feedback gegeben wurde, und zwar nur mit der Sternebewertung und dem Thema (zum Beispiel „Idee“), niemals mit Ihrer Nachricht.

Bewertungen und Rezensionen laufen über den Microsoft Store, gemäß den Bedingungen von Microsoft.

## Kinder

PageSafe ist nicht für Kinder gedacht. Wir erheben wissentlich keine Daten von Kindern.

## Änderungen

Wenn sich diese Erklärung ändert, wird die neue Version unter dieser Adresse mit einem neuen Datum veröffentlicht.

## Kontakt

Fragen? Schreiben Sie an longle.152.work@gmail.com.
