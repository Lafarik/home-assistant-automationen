# Home-Assistant-Automationen

Kopierfertige Automationen für Home Assistant zu meinen Artikeln auf [schaltzuhause.de](https://schaltzuhause.de) und [wattzuhause.de](https://wattzuhause.de). Alle stammen aus meinem laufenden System, bereinigt: Entity-IDs neutral benannt, persönliche Teile, Chat- und Geräte-IDs entfernt. Stand Dezember 2026, Home Assistant 2026.12.

## So verwendest du die Dateien

- Jede Datei ist im Format von `automations.yaml` geschrieben: eine Liste, jeder Eintrag mit eigener `id`. Du kannst sie ans Ende deiner `automations.yaml` hängen und die Automationen neu laden. Oder du legst im Editor eine neue Automation an, wählst „In YAML bearbeiten“ und fügst einen Eintrag ohne das führende `- ` und ohne die Zeile `id:` ein.
- Oben in jeder Datei steht, welche Entitäten du anpassen und welche Helfer du vorher anlegen musst. Die Entity-IDs sind Beispiele, Platzhalter in spitzen Klammern `<…>` musst du ersetzen.
- Meldungen gehen über die Telegram-Bot-Integration an deren Standard-Chat. Mit der Companion-App nimmst du stattdessen `action: notify.mobile_app_<dein_handy>` mit `data: {message: …}`. Wer keine Meldung will, löscht den Schritt.
- Rollläden: 0 % = zu, 100 % = offen.
- Teste neue Automationen zuerst mit „Ausführen“ und schau dir die Ablaufverfolgung an, bevor du dich auf sie verlässt.

## Übersicht

| Thema | Automation | Datei | Artikel |
|---|---|---|---|
| Rollladen | Hitzeschutz & TV-Beschattung (Koordinator) | [automation-hitzeschutz-tv-beschattung.yaml](rollladen/automation-hitzeschutz-tv-beschattung.yaml) | [Rollladen smart steuern](https://schaltzuhause.de/rollladen-smart-steuern) |
| Rollladen | Morgens nach Jahreszeit und Wochentag (4 Automationen) | [automation-morgens-nach-jahreszeit.yaml](rollladen/automation-morgens-nach-jahreszeit.yaml) | [Rollladen smart steuern](https://schaltzuhause.de/rollladen-smart-steuern) |
| Rollladen | Morgens bei der ersten Bewegung (Küche, Wohnzimmer) | [automation-morgens-bei-bewegung.yaml](rollladen/automation-morgens-bei-bewegung.yaml) | [Rollladen smart steuern](https://schaltzuhause.de/rollladen-smart-steuern) |
| Rollladen | Abends nach Sonnenuntergang (2 Automationen) | [automation-abends-nach-sonnenuntergang.yaml](rollladen/automation-abends-nach-sonnenuntergang.yaml) | [Rollladen smart steuern](https://schaltzuhause.de/rollladen-smart-steuern) |
| Rollladen | Gute Nacht mit Präsenzmelder und Nachtfreigabe | [automation-gute-nacht.yaml](rollladen/automation-gute-nacht.yaml) | [Rollladen smart steuern](https://schaltzuhause.de/rollladen-smart-steuern), [Aqara FP2](https://schaltzuhause.de/aqara-fp2-praesenzmelder-home-assistant) |
| Rollladen | Türgriff-Regel an der Küchentür (2 Automationen) | [automation-tuergriff.yaml](rollladen/automation-tuergriff.yaml) | [Rollladen smart steuern](https://schaltzuhause.de/rollladen-smart-steuern) |
| Präsenz | Stehlampe und Lichterkette aus, wenn das Wohnzimmer leer ist | [automation-stehlampe-aus-wenn-leer.yaml](praesenzmelder-fp2/automation-stehlampe-aus-wenn-leer.yaml) | [Aqara FP2 Präsenzmelder](https://schaltzuhause.de/aqara-fp2-praesenzmelder-home-assistant) |
| Raumklima | Hitzeschutz: Lüftungsstopp nach Etagen | [automation-lueftungsstopp-nach-etagen.yaml](raumklima-lueften/automation-lueftungsstopp-nach-etagen.yaml) | [Shelly Wall Display](https://schaltzuhause.de/shelly-wall-display-erfahrung) |
| Raumklima | Abends lüften nach absoluter Feuchte | [automation-abends-lueften.yaml](raumklima-lueften/automation-abends-lueften.yaml) | [Shelly Wall Display](https://schaltzuhause.de/shelly-wall-display-erfahrung) |
| Steckdose | 3D-Drucker nach dem Druck vom Netz trennen | [automation-3d-drucker-abschalten.yaml](steckdose-strommessung/automation-3d-drucker-abschalten.yaml) | [Smarte Steckdosen mit Strommessung](https://schaltzuhause.de/smarte-steckdose-strommessung) |
| Licht | Schranklicht per LD2410-Radar | [automation-schranklicht-radar.yaml](esphome-radar-licht/automation-schranklicht-radar.yaml) | [ESP-01 mit LD2410 im Schuppen](https://schaltzuhause.de/esphome-home-assistant#esp-01-mit-radar-ld2410-pr%C3%A4senz-im-schuppen) |
| Wärmepumpe | Günstigste Strompreis-Stunde: vorheizen oder Warmwasser laden (nur dynamischer Tarif, bei mir bis Dezember 2026) | [automation-guenstigste-stunde.yaml](waermepumpe-ebus/automation-guenstigste-stunde.yaml) | [Wärmepumpe per eBUS](https://wattzuhause.de/waermepumpe-ebus-home-assistant) |
| Wärmepumpe | PV-Überschuss in die Wärmepumpe | [automation-pv-ueberschuss.yaml](waermepumpe-ebus/automation-pv-ueberschuss.yaml) | [Wärmepumpe per eBUS](https://wattzuhause.de/waermepumpe-ebus-home-assistant) |
| Wärmepumpe | Anlagendruck zu niedrig oder zu hoch | [automation-anlagendruck-alarm.yaml](waermepumpe-ebus/automation-anlagendruck-alarm.yaml) | [Wärmepumpe per eBUS](https://wattzuhause.de/waermepumpe-ebus-home-assistant) |
| Wärmepumpe | Störung melden, wenn sie sich auswirkt | [automation-stoerung-alarm.yaml](waermepumpe-ebus/automation-stoerung-alarm.yaml) | [Wärmepumpe per eBUS](https://wattzuhause.de/waermepumpe-ebus-home-assistant) |
| Wärmepumpe | Warmwasser-Blockade (Speicher kalt, Wärmepumpe aus) | [automation-warmwasser-blockade-alarm.yaml](waermepumpe-ebus/automation-warmwasser-blockade-alarm.yaml) | [Wärmepumpe per eBUS](https://wattzuhause.de/waermepumpe-ebus-home-assistant), [Shelly Pro 3EM](https://wattzuhause.de/shelly-pro-3em-praxis) |
| Wärmepumpe | Wochenbericht am Montag | [automation-wochenbericht.yaml](waermepumpe-ebus/automation-wochenbericht.yaml) | [Wärmepumpe per eBUS](https://wattzuhause.de/waermepumpe-ebus-home-assistant), [Shelly Pro 3EM](https://wattzuhause.de/shelly-pro-3em-praxis) |
| Wärmepumpe | eBUS-Wächter: ebusd neu starten | [automation-ebusd-waechter.yaml](waermepumpe-ebus/automation-ebusd-waechter.yaml) | [Wärmepumpe per eBUS](https://wattzuhause.de/waermepumpe-ebus-home-assistant) |
| PV / evcc | Selbstheilung bei eingefrorenem PV-Wert | [automation-evcc-selbstheilung.yaml](evcc/automation-evcc-selbstheilung.yaml) | [evcc: PV-Überschuss laden](https://wattzuhause.de/evcc-pv-ueberschuss-laden) |

## Nicht in diesem Repo

- Die Automationen zur Futterhaus-Kamera mit Vogelerkennung liegen in einem eigenen Repo: [Lafarik/futterhaus-kamera-home-assistant](https://github.com/Lafarik/futterhaus-kamera-home-assistant).
- Automationen rund um Sicherheit und Anwesenheit veröffentliche ich bewusst nicht.

## Lizenz

[MIT](LICENSE). Nutzung auf eigene Verantwortung, vor allem bei allem, was eine Heizung oder Wärmepumpe steuert.
