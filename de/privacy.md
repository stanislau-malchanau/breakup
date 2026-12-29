---
title: "Datenschutzerklärung von No Contact: Breakup Reset"
lang: de
---

# Datenschutzerklärung von No Contact: Breakup Reset

*Dies ist eine Übersetzung. Weicht sie von der [englischen Fassung](../privacy) ab, ist die englische Fassung maßgeblich.*

Gültig ab: 2026-12-29

Diese Erklärung beschreibt, wie No Contact: Breakup Reset (auf deinem Home-Bildschirm „No Contact“, die „App“), entwickelt von Stanislau Malchanau („wir“, „uns“), mit deinen Informationen umgeht. Kurz gesagt: **Nichts, was du in der App schreibst, wird an deinen oder deine Ex, an uns oder an sonst jemanden geschickt. Die App hat keine Sendefunktion und kein Konto. Deine Nachrichten, Notizen und Daten bleiben auf deinem iPhone und, falls du iCloud nutzt, in deiner eigenen privaten iCloud, wo wir sie nicht sehen können. Das Mikrofon wird nur benutzt, solange du seine Taste hältst oder eingeschaltet hast, und der Ton wird nie aufgenommen.**

## 1. Daten, die die App speichert

Die App speichert auf deinem Gerät:

- die Nachrichten, die du der Henne gibst, statt sie zu schicken, mit Uhrzeit, Länge und deinen Antworten auf ihre Fragen (was du dir von einer Antwort erhofft hast, und am Morgen, ob du es noch willst);
- die Momente, die du markiert hast: dass du schreiben, anrufen oder ein Profil ansehen wolltest, und wann es vorbei war;
- Kontakte, die du notierst (dir wurde geschrieben, etwas Sachliches, du hast nachgesehen, du hast etwas geschickt), mit Uhrzeit und einer Notiz, falls du eine hinzufügst;
- den Tag, ab dem du zählst, und frühere Geschichten, falls du eine beendet und eine neue begonnen hast;
- deinen Plan für schwere Stunden, die Worte an dich selbst und die schweren Tage, die du hinzufügst;
- Name und Telefonnummer eines Menschen deiner Wahl zum Anrufen, nur wenn du ihn hinzufügst;
- wann du ins Mikrofon geschrien hast, wie viele Sekunden und ungefähr wie laut (Abschnitt 4);
- deine Einstellungen, was die App dir schon gezeigt hat, und eine unfertige Nachricht im Feld.

Die App fragt nie nach deinem Namen oder nach dem Namen des Menschen, dem du nicht schreiben willst.

Schaltest du „Texte für immer wegpicken“ ein, wird der Text jeder neuen Nachricht zwei Minuten, nachdem du sie der Henne gegeben hast, gelöscht; nur Uhrzeit und Länge bleiben.

Solche Aufzeichnungen können sensibel sein. Wir betreiben keine Server, die sie empfangen, wir haben keinen Zugriff darauf, und die App schickt sie nie an einen Online-KI-Dienst.

## 2. iCloud

Bist du bei iCloud angemeldet, bewahrt die App über CloudKit von Apple eine Kopie deiner Aufzeichnungen in der privaten Datenbank deines eigenen iCloud-Accounts auf, damit sie auf einem neuen iPhone zurückkommen und auf deinem zweiten erscheinen. Was du schreibst (Nachrichten, Notizen, Worte an dich, Pläne, schwere Tage, Name und Nummer), kommt in Felder, die CloudKit verschlüsselt. Diese Kopie hängt nicht von einem Abo ab. Wir können sie weder sehen noch lesen. Ändert sich ein Eintrag, kann der Push-Dienst von Apple die App wecken, damit sie die Änderung holt; diese Mitteilung enthält keine deiner Daten. Du kannst das in den iOS-Einstellungen > [dein Name] > iCloud für die App ausschalten. Auch das iCloud-Backup deines iPhone kann Daten der App enthalten, zu den Bedingungen von Apple.

## 3. Worte über Tod oder Selbstverletzung

Gibst du der Henne eine Nachricht, vergleicht die App sie auf deinem iPhone mit einer kurzen Liste von Wendungen über Tod und Selbstverletzung. Passt eine, bietet dir eine ruhige Zeile an, einen Menschen anzurufen. Der Treffer wird nicht als solcher gespeichert, niemandem gemeldet, sperrt nichts und gehört nicht zu unserer Nutzungsstatistik.

## 4. Mikrofon und Sprache

Du kannst sprechen oder schreien, statt zu tippen. Das ist freiwillig, und iOS fragt dich vorher um Erlaubnis.

- Das Mikrofon hört nur zu, solange du seine Taste hältst, oder nachdem du es mit einem Tippen eingeschaltet hast, bis du wieder tippst, und nie länger als anderthalb Minuten am Stück.
- Der Ton wird auf Lautstärke gemessen, direkt auf dem iPhone in Text umgewandelt und ist sofort weg. Er wird nie aufgenommen, gespeichert oder gesendet, weder an uns noch an Apple.
- Die Worte erscheinen im Nachrichtenfeld, als hättest du sie getippt.
- Hat dein iPhone das Sprachmodell für die Spracherkennung auf dem Gerät noch nicht, lädt iOS es einmal über WLAN von Apple. Nichts, was du sagst, gehört zu diesem Download.
- Nach einem Schrei speichert die App die Uhrzeit, die Zahl der Sekunden und die ungefähren Dezibel. Keinen Ton.

## 5. Mitteilungen, Widgets und Live-Aktivitäten

Erinnerungen werden auf deinem iPhone geplant, und nur wenn du Mitteilungen erlaubst. Ihr Text enthält nie deine Nachrichten; eine Erinnerung vor deiner schweren Stunde kann den Plan wiederholen, den du selbst geschrieben hast. Widgets zeigen die Zahl der Tage und die Henne aus Daten auf deinem Gerät; das Widget auf dem Sperrbildschirm zeigt eine Zahl und sagt nicht, was sie zählt.

Solange die Henne deine Nachricht hält, kann eine Live-Aktivität einen Balken für zwei Minuten zeigen, ohne ein Wort über die Nachricht. Damit er bei geschlossener App rechtzeitig verschwindet, schickt die App unserem kleinen Relay-Server das Push-Token von Apple für diese Live-Aktivität und die Uhrzeit, zu der sie endet. Text, Zahl der Tage, Name, E-Mail-Adresse, Account oder Gerätekennung werden nicht geschickt. Der Server gibt die Aktualisierung an den Push-Dienst von Apple weiter und löscht Token und Uhrzeit gleich danach. Er läuft auf Cloudflare Workers; wie jeder Internetdienst sieht Cloudflare bei der Zustellung die IP-Adresse einer Anfrage und kann für Sicherheit und Zuverlässigkeit kurzzeitig technische Protokolle nach der eigenen Datenschutzerklärung aufbewahren (https://www.cloudflare.com/privacypolicy/); wir speichern diese Adresse nicht. Schaltest du Live-Aktivitäten für die App in den iOS-Einstellungen aus, wird nichts geschickt.

## 6. Käufe

Abos werden von Apple über den App Store verkauft und abgewickelt. Wir erhalten deine Zahlungsdaten nicht. Apple teilt der App mit, ob dein Abo aktiv ist, welchen Plan du zu welchem Preis gewählt hast, ob die Verlängerung eingeschaltet ist und ob für deinen Apple Account ein Angebot verfügbar ist. Apple teilt außerdem unserem Relay-Server mit, wenn sich ein Abo verlängert, gekündigt wird, endet oder erstattet wird; wir nutzen das nur als Statistik. Abschnitt 7 sagt, was davon in unsere Nutzungsstatistik geht.

## 7. Nutzungsstatistik und Absturzberichte

Um zu erfahren, was hilft und wo die App im Weg steht, sendet sie anonyme Nutzungssignale an TelemetryDeck, einen Analysedienst der TelemetryDeck GmbH (Augsburg, Deutschland) mit Servern in der EU. Abgesehen von der quelloffenen Godot-Engine, die die Welt der Henne zeichnet und nichts sendet, ist das der einzige Code in der App, der nicht von Apple oder von uns kommt.

Ein Signal nennt eine Handlung in der App und nichts über ihren Inhalt: zum Beispiel, dass ein Schritt des ersten Starts beendet, der Henne eine Nachricht gegeben, ein Meilenstein erreicht oder die Sperre eingeschaltet wurde, dass die Abo-Seite oder ein Angebot gezeigt, ein Plan gewählt oder ein Abo begonnen, verlängert, wiederhergestellt, beendet oder erstattet wurde, dass die App um eine Bewertung gebeten hat, oder, als kurzer Fehlercode, dass etwas nicht funktioniert hat, etwa weil der App Store nicht antwortet. Dazu kommen ein auf die Stunde gerundeter Zeitstempel und allgemeine technische Angaben: die Versionen der App und von iOS, das Gerätemodell, Sprache, Region und Zeitzone sowie Anzeige- und Bedienungshilfen wie Dunkelmodus oder Textgröße. Beginnt oder verlängert sich ein Abo, enthält das Signal auch den Plan, seinen in US-Dollar umgerechneten Preis, die Währung und das Land deines App Store, damit wir sehen, welche Pläne gewählt werden.

Ein Signal enthält nie den Text oder die Länge einer Nachricht, ein Datum, die Zahl deiner Tage, die Art eines notierten Kontakts, deine Antworten an die Henne, deinen Plan, deine Worte an dich, die Tatsache, dass dir Hilfe angeboten wurde, deinen Namen, deine E-Mail-Adresse, deinen Apple Account oder deinen Standort. Deine Installation wird nur über eine zufällige Kennung erkannt, die die App vor dem Senden mit Salt versieht und hasht, sodass sich die Signale weder zu dir zurückverfolgen noch über Apps hinweg verfolgen lassen. TelemetryDeck speichert keine IP-Adressen und verwendet keine Cookies. Wir betrachten diese Signale nur als Statistik, um die App zu verbessern; wir verkaufen sie nicht, geben sie nicht an Werbetreibende weiter und nutzen sie nicht, um dich zu verfolgen. Die App enthält keinen Werbe- oder Tracking-Code und verfolgt dich nicht über andere Apps oder Websites.

Unabhängig davon: Teilst du in den iOS-Einstellungen > „Datenschutz & Sicherheit“ > „Analyse & Verbesserungen“ Analysedaten mit App-Entwicklern, kann Apple uns zusammengefasste, anonyme Nutzungsstatistiken und Absturzberichte geben. Sie identifizieren dich nicht.

## 8. Game Center

Die App zählt Erfolge für Tage ohne Kontakt und für Tage mit der App. Sie bleiben in der App, bis du „In Game Center zeigen“ einschaltest. Bist du dann bei Game Center angemeldet, werden die erreichten Erfolge unter deinem Game Center-Account an Game Center von Apple gemeldet und nach der Datenschutzrichtlinie von Apple behandelt (https://www.apple.com/legal/privacy/). Ein Erfolg sagt nur, dass ein Meilenstein erreicht wurde. Freunde, mit denen du Game Center teilst, können sehen, dass du die App benutzt und was du erreicht hast; das steuerst du in den iOS-Einstellungen > Game Center. Schaltest du den Schalter aus oder wählst du „Alles löschen“, bittet die App Game Center, sie zu entfernen. Wir erhalten deine Game Center-Identität nicht.

## 9. Face ID, Kontakte und Dateien, die du verschickst

- **Face ID oder Touch ID.** Sperrst du deine Notizen, prüft iOS selbst, wer du bist, und sagt der App nur Ja oder Nein. Die App erhält nie Daten deines Gesichts oder Fingerabdrucks.
- **Kontakte.** Die App hat keinen Zugriff auf dein Adressbuch. Wenn du auswählst, wen du anrufen willst, zeigt iOS seine eigene Liste und gibt der App nur den einen Eintrag, auf den du tippst. Angerufen wird nur, wenn du darauf tippst.
- **Export.** Die Textdatei mit deinen Nachrichten entsteht auf deinem Gerät und geht nur dorthin, wohin du sie über das Teilen-Menü schickst. Sie enthält, was du geschrieben hast, also teile sie nur mit Menschen, denen du vertraust.
- **Uns schreiben.** „Schreib uns“ öffnet deine Mail-App mit einer E-Mail, die Gerätemodell sowie iOS- und App-Version nennt. Du siehst alles, bevor du sie abschickst. Wir nutzen deine E-Mail nur, um dir zu antworten.

## 10. Keine Therapie, keine Hilfe im Notfall

Die App ist ein Werkzeug, um eine Nachricht nicht zu schicken. Sie ist weder ein Medizinprodukt noch eine Therapie und kein Krisendienst. Bist du in Gefahr oder denkst du daran, dein Leben zu beenden, ruf den Notruf an oder such dir ein Hilfetelefon auf https://findahelpline.com. Diese Website wird von anderen betrieben und hat ihre eigene Datenschutzerklärung; die App öffnet sie nur dann in deinem Browser, wenn du darauf tippst.

## 11. Was die App nicht tut

Die App liest weder deine Nachrichten noch Anrufe, Fotos, Standort, Kontakte oder Gesundheitsdaten, sie weiß nicht, um wen es geht, und kann diese Person nicht erreichen, und sie hat kein Konto, keine Anmeldung, keine Werbung, keinen Chat und keinen öffentlichen Feed.

## 12. Kinder

Die App ist für Menschen ab 13 Jahren gemacht. Sie richtet sich nicht an Kinder unter 13 und sammelt wissentlich von niemandem personenbezogene Daten, auch nicht von Kindern unter 13 (oder dem entsprechenden Alter in deinem Land). Alles, was jemand eingibt, bleibt auf dem eigenen Gerät und in der eigenen iCloud.

## 13. Aufbewahrung und Löschung

Daten bleiben, solange du sie behältst. Du kannst jederzeit den Text einer Nachricht oder einen Kontakt löschen, Texte sich selbst löschen lassen („Texte für immer wegpicken“) und mit „Alles löschen“ in den Einstellungen alles entfernen, von diesem iPhone und aus deiner iCloud. Löschst du die App, verschwinden ihre Daten vom iPhone; die Kopie in iCloud lässt sich in den iOS-Einstellungen > [dein Name] > iCloud > „Speicher“ löschen. Da wir keine Kopie haben, gibt es für uns nichts weiter zu löschen. Nutzungssignale sind anonym und lassen sich dir nicht zuordnen, und unser Relay-Server behält kein Token einer Live-Aktivität nach ihrem Ende, daher gibt es auch dort keinen persönlichen Eintrag, den man suchen oder löschen könnte.

Damit ein gelöschter Eintrag nicht von deinem anderen iPhone zurückkommt, bleibt an seiner Stelle in der App und in deiner iCloud eine leere Markierung: eine zufällige Nummer und der Zeitpunkt der Löschung, nichts vom Inhalt.

Weder das Löschen deiner Aufzeichnungen noch das Löschen der App kündigt ein Abo. Du kündigst es in den iOS-Einstellungen > [dein Name] > „Abonnements“.

## 14. Deine Rechte

Je nachdem, wo du lebst (zum Beispiel nach der DSGVO in der EU, der UK GDPR, CCPA/CPRA in Kalifornien, APPI in Japan, PIPA in Korea oder LGPD in Brasilien), kannst du das Recht haben, deine personenbezogenen Daten einzusehen, zu berichtigen, zu löschen oder zu übertragen und ihrer Verarbeitung zu widersprechen oder sie einzuschränken. Da wir deine Daten nicht haben, übst du diese Rechte wie oben beschrieben direkt auf deinem Gerät und in iCloud aus; der Export gibt dir deine Nachrichten als Textdatei. Du kannst uns außerdem mit jedem Anliegen und jeder Frage schreiben und dich bei deiner Datenschutzbehörde beschweren.

Wir verkaufen oder teilen keine personenbezogenen Daten im Sinne von CCPA/CPRA.

## 15. Änderungen

Ändert sich diese Erklärung, aktualisieren wir das Datum oben und sagen dir wesentliche Änderungen in der App.

## 16. Kontakt

Stanislau Malchanau, Belarus
E-Mail: 7tam.official@gmail.com
